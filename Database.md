The database that is used to contain the data used for analysis in the Language Insights Project is described here. The data is contained in the following tables:

 * `review`
 * `bug`
 * `vulnerability`
 * `review_bug`
 * `message`
 * `token`

In the subsections that follow, each of these tables are described in detail with specific attention given to the role of each column in the table.

## `review`

Each row in this table represents a code review in the Chromium project. The data stored in this table was retrieved from Google's code review system (https://codereview.chromium.org/) using its RESTful API.

### Columns

 * `id` - The unique identifier of the code review in Google's code review system.
 * `is_open` - `true` if the code review is still open, `false` otherwise.
 * `was_committed` - `true` if the code review concluded with a patch set being committed to the source code repository, `false` otherwise.
 * `missed_vulnerability` - `true` if the code review includes at least one file that was fixed for a vulnerability after the code review was committed, `false` otherwise.
 * `created` - The date and time the code review was created in the Google's code review system.
 * `num_messages` - The number of messages in the code review.
 * `document` - A `jsonb` type column containing the JSON document representing the code review as retrieved from the Google's code review system using their RESTful API. The JSON document is transformed to introduce new (aggregated) fields that aid in improving the performance of certain queries.

## `bug`

Each row in this table represents an issue in the Chromium project. The data stored in this table was retrieved from the Google's issue tracking system (https://bugs.chromium.org/p/chromium).

**Note**: Google uses [Monorail](https://chromium.googlesource.com/infra/infra/+/master/appengine/monorail), an open-source issue tracking solution built by Google, to track issues in Chromium and other projects related to Chromium. Monorail has an RESTful API, however, as of this writing, access to Monorail API is restricted. The data in this table was manually collected by exporting, as CSV, the search results shown on the web interface to Monorail.

### Columns

 * `id` - The unique identifier of the bug in Google's issue tracking system.
 * `type` - The type of the bug. "Bug", "Bug-Regression", "Feature", "Bug-Security", and "Compat" are some examples of bug types.
 * `status` - The status of the bug. "WontFix", "Fixed", "Duplicate", "Verified", and "Archived" are some examples of bug statuses.
 * `document` - A `jsonb` type column containing the JSON document representing the bug as retrieved from the Google's issue tracking system. As mentioned earlier, the data stored in this table was manually downloaded as CSV. With forward-compatibility in mind, the CSV was converted to JSON and stored in this column.

## `vulnerability`

Each row in this table is a mapping between a bug identifier and a Common Vulnerabilities and Exposures (CVE) identifier. A single bug may have one or more CVE identifiers associated with it.

### Columns

 * `bug_id` - Foreign key to `bug.id` identifying the bug that resolved the vulnerability.
 * `cve` - The CVE identifier identified from bugs in `bug` table. Google's issue tracking system uses a separate field called `cve` to tag a bug with a CVE identifier.
 * `source` - The source from which the mapping between a bug and the CVE was identified. The possible values for this field are:
   * `monorail` - Indicates that the mapping was identified through information obtained from the Google's issue tracking system (Monorail).
   * `blog` - Indicates that the mapping was identified through information obtained from the [Chrome Releases Blog](https://chromereleases.googleblog.com/).
   * `manual` - Indicates that the mapping was identified through manual approaches, which may involve using the [CVE directory](http://cve.mitre.org/) or other similar public databases.
  
  The `source` field was primarily introduced to enable tracking of information for verification.

## `review_bug`

Each row in this table is a mapping between a review identifier and a bug identifier.

### Columns

 * `review_id` - Foreign key to `review.id`.
 * `bug_id` - Foreign key to `bug.id`.

## `message`

Each row in this table represents a message in a code review.

### Columns

 * `id` - Automatically generated unique identifier.
 * `posted` - The date and time when the message was posted.
 * `sender` - The email address of the reviewer posting the message.
 * `text` - The *cleaned* text from the message. Cleaning a message involves removal of (1) quoted text from the message that this message is a response to (2) hyperlinks to code reviews (3) multiple adjacent newlines.
 * `review_id` - Foreign key to `review.id` that represents the review that the message belongs to.

## `token`

Each row in this table represents a token (i.e. a single word) from a message in a code review.

### Columns

 * `id` - Automatically generated unique identifier.
 * `text` - The raw text of the token.
 * `base` - The base form of the text. Currently, the base form is obtained through lemmatization.
 * `frequency` - The number of times the text appears in the message.
 * `pos` - The part of speech that the text is associated with in the message.
 * `message_id` - Foreign key to `message.id`.