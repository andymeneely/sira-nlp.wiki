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