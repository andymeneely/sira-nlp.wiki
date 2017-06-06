## 1: [Database Index](https://github.com/andymeneely/sira-nlp/issues/2)

The approach to identifying all code reviews that include a particular file requires the `review.document` column (which is of type `jsonb`) to be indexed for improved query performance. `json` and `jsonb` typed columns in PostgreSQL are typically indexed using the Generalized Inverted Index (GIN) in PostgreSQL. PostgreSQL supports two different operator classes for GIN indexes: `jsonb_ops` and `jsonb_path_ops`. For more information on the differences between these two operator classes, refer to the PostgreSQL article on [`jsonb` Indexing](https://www.postgresql.org/docs/9.5/static/datatype-json.html#JSON-INDEXING).

### Limitation

The GIN index only improves the performance of queries that operate at the top-level of the JSON document. The limitation may be overcome using the [indexes on expressions](https://www.postgresql.org/docs/8.1/static/indexes-expressional.html) feature of PostgreSQL. However, the structure of the JSON document stored in the `review.document` column prevents the creation of an index based on expressions.

#### Example

The structure of the JSON document stored in `review.document` column follows a pattern shown below.

```json
{
    "issue": 1,
    "patchsets": {
        "1": {
            "files": {
                "path/to/foo.c": {"id": 10001},
                "path/to/bar.c": {"id": 10002}
            }
        },
        "2": {
            "files": {
                "path/to/foo.c": {"id": 20001},
                "path/to/bar.c": {"id": 20002},
                "path/to/baz.c": {"id": 20003},
            }
        }
    }
}
```

The query to identify all code reviews that include the file `path/to/baz.c` is shown below.

```postgresql
SELECT interim.id
FROM (
    SELECT r.id, jsonb_object_keys(value #> '{"files"}') AS file
    FROM review r, jsonb_each(jsonb_extract_path(r.document, 'patchsets'))
) interim
WHERE interim.file LIKE 'path/to/baz.c';
```

The output from `EXPLAIN ANALYZE` (included below) for this query before and after adding the index to the `review.document` column shows no marked difference.

**Before Creation of Index**

```postgresql-console
                                                           QUERY PLAN
--------------------------------------------------------------------------------------------------------------------------------
 Subquery Scan on interim  (cost=0.01..139615762.38 rows=39421850 width=8) (actual time=96558.512..96558.512 rows=0 loops=1)
   Filter: (interim.file ~~ 'path/to/baz.c'::text)
   Rows Removed by Filter: 19340296
   ->  Nested Loop  (cost=0.01..41061137.38 rows=7884370000 width=40) (actual time=0.068..93260.736 rows=19340296 loops=1)
         ->  Seq Scan on review r  (cost=0.00..62413.37 rows=788437 width=469) (actual time=0.034..427.952 rows=788437 loops=1)
         ->  Function Scan on jsonb_each  (cost=0.01..1.00 rows=100 width=32) (actual time=0.105..0.106 rows=2 loops=788437)
 Planning time: 0.155 ms
 Execution time: 96558.545 ms
(8 rows)
```

**After Creation of Index**

```postgresql-console
                                                           QUERY PLAN
--------------------------------------------------------------------------------------------------------------------------------
 Subquery Scan on interim  (cost=0.01..139615762.38 rows=39421850 width=8) (actual time=105267.175..105267.175 rows=0 loops=1)
   Filter: (interim.file ~~ 'path/to/baz.c'::text)
   Rows Removed by Filter: 19340296
   ->  Nested Loop  (cost=0.01..41061137.38 rows=7884370000 width=40) (actual time=0.130..101909.068 rows=19340296 loops=1)
         ->  Seq Scan on review r  (cost=0.00..62413.37 rows=788437 width=469) (actual time=0.018..439.074 rows=788437 loops=1)
         ->  Function Scan on jsonb_each  (cost=0.01..1.00 rows=100 width=32) (actual time=0.116..0.116 rows=2 loops=788437)
 Planning time: 1.606 ms
 Execution time: 105267.305 ms
(8 rows)
```

### Solution

The design decision to overcome the limitations of the GIN index is to introduce a new field to the JSON document stored in the `review.document` column. The new field, named `files`, will be an array of strings containing a union of all the file names from all the patchsets in the code review. The new field enables the creation of a GIN index based on the expression `document -> 'files'`.

The introduction of the `files` field simplifies the query while improving its performance. The query and the output from the `EXPLAIN ANALYZE` of the query are shown below:

```postgresql
SELECT r.id
FROM review r
WHERE r.document -> 'files' @> '["path/to/baz.c"]';
```

```postgresql-console
                                                               QUERY PLAN
----------------------------------------------------------------------------------------------------------------------------------------
 Bitmap Heap Scan on review r  (cost=16.98..460.24 rows=126 width=8) (actual time=0.025..0.025 rows=0 loops=1)
   Recheck Cond: ((document -> 'files'::text) @> '["path/to/baz.c"]'::jsonb)
   ->  Bitmap Index Scan on idxgin_review_document_files  (cost=0.00..16.95 rows=126 width=0) (actual time=0.021..0.021 rows=0 loops=1)
         Index Cond: ((document -> 'files'::text) @> '["path/to/baz.c"]'::jsonb)
 Planning time: 0.165 ms
 Execution time: 0.070 ms
(6 rows)
```

---
## 2: [Manual Addition of Certain Missing Bugs](https://github.com/andymeneely/sira-nlp/issues/5)

One of the key pieces of information in the project is the mapping between vulnerabilities (identified by their CVE) and bugs. The most accurate source from which to identify the mapping is the Google's issue tracking system, Monorail. Unfortunately, the vulnerability information in Monorail is not exhaustive. To overcome this limitation, a decision was made to identify bug-vulnerability mapping from other sources such as the [Chrome Releases Blog](https://chromereleases.googleblog.com/), through the list of references on the [CVE directory](http://cve.mitre.org/), or any other online source. The files `app/data/vulnerabilities/blog.csv` and `app/data/vulnerabilities/manual.csv` contain the mappings identified from the Chrome Releases Blog and other online sources (including the CVE directory), respectively.

### Limitation

The limitation, however, is that some of the bugs contained in `blog.csv` and `manual.csv` files are publicly inaccessible due to security reasons. Consequently, a mapping between a vulnerability and a bug in the `vulnerability` database table cannot be created due to missing primary key in the `bug` table.

**Note**: Please read the Wiki on database for information on the structure of the database.

### Solution

The solution, rather a workaround, to the limitation is to manually add the missing bugs to the `bug` table to allow creation of the mapping between vulnerabilities and bugs. The manually added bug will have the following values for its fields:

 * `bug.id`: The identifier from the `blog.csv` or `manual.csv` file.
 * `bug.status`: `Redacted`, to help separate the manually added bugs.
 * `bug.type`: `Bug-Security`, to follow existing conventions.
 * `bug.document` = `{}`, an empty dictionary in Python cast to JSON.

---
## 3: [TF-IDF via manage.py](https://github.com/andymeneely/sira-nlp/issues/8)

Previously, TF-IDF was calculated without using the database by traversing local copies of the reviews in `json` format. Now, TF-IDF queries the database for the information it needs for calculations.

TF-IDF can be run via the command line:
``` bash
    ENV='DEV' ./manage.py tfidf [-id ID] [-year YEAR] [--lemma] term
```

In order to run, the user must supply an `-id` or a `-year`. `-id` is a unique review ID. If both options are specified, the `-year` option will be ignored. `term` is the token to calculate TF-IDF on. `--lemma` is an optional argument that defaults to `False`. If included, the TF-IDF calculation will be based on the lemma of `term`.

### app/queryStrings.py

The file [/app/queryStrings.py](https://github.com/andymeneely/sira-nlp/blob/master/app/queryStrings.py) contains a collection of functions for querying the database directly. By passing arguments to these functions, TF-IDF can be calculated for any word/lemma for a single review, or for all of the reviews in a designated year. Currently, this file only contains functions directly related to TF-IDF calculations.

### Forthcoming

I plan to add the ability for the `-year` argument to be a list of years.

### Examples

``` bash
    # This will calculate TF-IDF of the term 'bug' for the review with ID=1286193008
    # against all of the reviews in the database.
    ENV='DEV' ./manage.py tfidf -id=1286193008 bug

    # Output: [INF] TF-IDF for term 'bug' in review 1286193008 is 0.003.

    # This will exhibit the same behavior as the previous example, ignoring the -year
    # option.
    ENV='DEV' ./manage.py tfidf -id=1286193008 -year=2016 bug

    # This will calculate the TF-IDF of the term 'bug' for every review from 2016. The
    # document-frequency is calculated based on the review from 2016, not all of the
    # reviews in the database.
    ENV='DEV' ./manage.py tfidf -year=2016 bug

    # Output: [INF] TF-IDF for reviews from 2016:
    #         [INF] TF-IDF for term 'bug' in review 2149523002 is 0.001.
    #         [INF] Skipping 21 reviews where TF-IDF was 0.

    # This will calculate the TF-IDF of the lemma of 'bugs' ('bug') for the review with
    # ID=1286193008
    ENV='DEV' ./manage.py tfidf -id=1286193008 --lemma bugs

    # Output: [INF] Using lemma 'bug' for term 'bugs'.
    #         [INF] TF-IDF for term 'bug' in review 1286193008 is 3.438.
```

---
## 4: [Lemmatization & Tokenization](https://github.com/andymeneely/sira-nlp/issues/11)

Emily and Cissi expressed concern over using NLTK's WordNetLemmatizer based on past experiences. They suggested switching to [SpaCy](https://spacy.io/). I have re-implemented `/app/lib/nlp/lemmatizer.py` to use SpaCy, but there were slight inconsistencies between the tokens from NLTK and the lemmas from SpaCy. To avoid this altogether, I re-implemented `/app/lib/nlp/tokenizer.py` using SpaCy as well.

### Problems:

- SpaCy is exceptionally slow. We believe this is due to it spinning up multiple threads for completing simple operations; this likely results in the high memory usage we've seen on the server.
- In an attempt to make lemmatization faster and more accurate, I looked into other libraries. NLTK, [gensim](https://radimrehurek.com/gensim/), and [TextBlob](https://textblob.readthedocs.io/en/dev/) all use the WordNetLemmatizer, which, as Emily and Cissi suggested, is prone to mistakes. There is no significant difference in speed between these three libraries.
- SpaCy is the only reputable python library I could find that uses a different algorithm, which as we have seen, is very accurate, but horribly slow. I refactored some of my implementation of SpaCy (yet to be pushed), and gained some speed up, but it is still too slow to be a viable lemmatizer for our needs.
- Based on a suggestion from Cissi, I looked at the [documentation](http://www.nltk.org/_modules/nltk/stem/wordnet.html#WordNetLemmatizer) for NLTK's WNL, and found that part of the reason it is so inaccurate is because it assumes that every token you give it is a noun, <b>unless</b> you give it a different part-of-speech tag. I tried giving the WNL a POS tag along with the token and saw a large increase in accuracy (with a tiny decrease in speed), but still many errors (see below for examples).
- Based on the errors I have seen, I tried using a few different techniques for correcting these errors, including the use of the [CMUDICT](http://www.speech.cs.cmu.edu/cgi-bin/cmudict) partnered with [Levenshtein distance](https://en.wikipedia.org/wiki/Levenshtein_distance), and another [library](https://www.nodebox.net/code/index.php/Linguistics#verb_conjugation) that claims the ability to uninflect verbs. The former attempt drastically reduced the speed of lemmatization (but it was still faster than using SpaCy), and the latter was unsuccessful.

### Example Lemmatization Errors

| Input Token              | Old NLTK Output              | SpaCy Output                        |
|:-------------------------|:-----------------------------|:------------------------------------|
| as                       | <b>&#10007;</b> a            | <b>&#10004;</b> as                  |
| checked                  | <b>&#10007;</b> checked      | <b>&#10004;</b> check               |
| 've                      | <b>&#10007;</b> 've          | <b>&#10007;</b> ' , ve              |
| tear-down                | <b>&#10004;</b> tear-down    | <b>&#10007;</b> tear, -, down       |
| committed                | <b>&#10007;</b> committed    | <b>&#10004;</b> commit              |
| closer                   | <b>&#10004;</b> closer       | <b>&#10007;</b> close               |
| rewrote                  | <b>&#10007;</b> rewrote      | <b>&#10004;</b> rewrite             |
| chopped                  | <b>&#10007;</b> chopped      | <b>&#10004;</b> chop                |
| uploaded                 | <b>&#10007;</b> uploaded     | <b>&#10004;</b> upload              |
| pass                     | <b>&#10007;</b> pas          | <b>&#10004;</b> pass                |
| l-g-t-m                  | <b>&#10004;</b> l-g-t-m      | <b>&#10007;</b> l, -, g, -, t, -, m |
| left                     | <b>&#10007;</b> left         | <b>&#10004;</b> leave               |
| created                  | <b>&#10007;</b> created      | <b>&#10004;</b> create              |
|                          |                              |                                     |
| ENV='PROD'<br>-year=2008 | <b>&#10004;</b> 10.2 seconds | <b>&#10007;</b> 87.8 minutes        |

In summary, SpaCy tries to <em>correct</em> the tokens it is given by splitting hyphenated `-`, backticked `\`` and apostrophized `'` phrases into their own tokens. I would consider these errors. NLTK assumes the tokens it is given are correct, but it usually fails to uninflect verbs (turn past- and future-tense verbs into their base, or present-tense form).

I also saw these very interesting differences that I don't know what to make of:

| Input Token(s)                            | NLTK Output                              | SpaCy Output                           |
|:-----------------------------------------:|:----------------------------------------:|:--------------------------------------:|
| better                                    | well                                     | good                                   |
| I, removed, the, comment, and, merged, the, two, conditions, ., Done, ., Done, . | I, remove, the, comment, and, merge, the, two, condition, ., Done, ., Done, .    | i, remove, the, comment, and, merge, the, two, condition, ., do, ., done, .  |

### Conclusions

SpaCy, while more accurate, just isn't viable due to it's slow processing and high memory usage. I believe it may be possible to try and correct the errors in lemmatization from NLTK, but it will take some time (unless I simply hardcode every error I observe). What do you think?

### Fix

I have implemented a few fixes to the NLTK lemmatization process. Using a list of verbs and their conjugations ([source](https://www.nodebox.net/code/index.php/Linguistics)), I check and see if the returned lemma is one of those conjugations, and if it is, I use the unconjugated (uninflected) verb as the lemma. There are a few other checks I do (such as turning `'ll` into `well` and `'m` into `am`).

### Results

| Input Token              | Old NLTK Output              | SpaCy Output                        | New NLTK Output              |
|:-------------------------|:-----------------------------|:------------------------------------|:-----------------------------|
| as                       | <b>&#10007;</b> a            | <b>&#10004;</b> as                  | <b>&#10004;</b> as           |
| checked                  | <b>&#10007;</b> checked      | <b>&#10004;</b> check               | <b>&#10004;</b> check        |
| 've                      | <b>&#10007;</b> 've          | <b>&#10007;</b> ' , ve              | <b>&#10004;</b> have         |
| tear-down                | <b>&#10004;</b> tear-down    | <b>&#10007;</b> tear, -, down       | <b>&#10004;</b> tear-down    |
| committed                | <b>&#10007;</b> committed    | <b>&#10004;</b> commit              | <b>&#10004;</b> commit       |
| closer                   | <b>&#10004;</b> closer       | <b>&#10007;</b> close               | <b>&#10004;</b> closer       |
| rewrote                  | <b>&#10007;</b> rewrote      | <b>&#10004;</b> rewrite             | <b>&#10004;</b> rewrite      |
| chopped                  | <b>&#10007;</b> chopped      | <b>&#10004;</b> chop                | <b>&#10004;</b> chop         |
| uploaded                 | <b>&#10007;</b> uploaded     | <b>&#10004;</b> upload              | <b>&#10004;</b> upload       |
| pass                     | <b>&#10007;</b> pas          | <b>&#10004;</b> pass                | <b>&#10004;</b> pass         |
| l-g-t-m                  | <b>&#10004;</b> l-g-t-m      | <b>&#10007;</b> l, -, g, -, t, -, m | <b>&#10004;</b> l-g-t-m      |
| left                     | <b>&#10007;</b> left         | <b>&#10004;</b> leave               | <b>&#10004;</b> leave        |
| created                  | <b>&#10007;</b> created      | <b>&#10004;</b> create              | <b>&#10004;</b> create       |
|                          |                              |                                     |                              |
| ENV='PROD'<br>-year=2008 | <b>&#10004;</b> 10.2 seconds | <b>&#10007;</b> 87.8 minutes        | <b>&#10004;</b> 14.5 minutes |

### Conclusions

As you can see, all of the known errors from the previous NLTK lemmatization process have been fixed. We lost a little bit of speed, but overall, we've made a huge improvement over SpaCy!