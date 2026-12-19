# Book APIs: Open Library and Google Books

Research done on 2026-12-18 from each API's official pages. The decision is
[ADR 0008](../decisions/0008-open-library-book-source.md).

## Comparison

| Topic           | Open Library                                                                                                                                                                                           | Google Books                                                                                                                                                                                                                        |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Who runs it     | The Internet Archive                                                                                                                                                                                   | Google                                                                                                                                                                                                                              |
| Key needed      | No                                                                                                                                                                                                     | Yes: "Requests to the Books API for public data must be accompanied by an identifier, which can be an API key or an access token" ([using](https://developers.google.com/books/docs/v1/using))                                      |
| Search endpoint | `https://openlibrary.org/search.json` ([search](https://openlibrary.org/dev/docs/api/search))                                                                                                          | `https://www.googleapis.com/books/v1/volumes?q=…` ([using](https://developers.google.com/books/docs/v1/using))                                                                                                                      |
| Search by       | `q`, and `title` / `author` in the page's examples; `sort`, `lang`, `fields`, `page` / `limit`                                                                                                         | `q` with keywords `intitle:`, `inauthor:`, `inpublisher:`, `subject:`, `isbn:`, `lccn:`, `oclc:`                                                                                                                                    |
| Page size       | `limit` (no maximum stated on the page)                                                                                                                                                                | `maxResults`: default 10, "the maximum allowable value is 40"                                                                                                                                                                       |
| Results are     | Works by default ("editions" through `fields`)                                                                                                                                                         | Volumes                                                                                                                                                                                                                             |
| Rate limits     | "1 request per second" unidentified, "3 requests per second" with a `User-Agent` and a contact ([developers](https://openlibrary.org/developers/api))                                                  | Per project, set in the Google Cloud console (figures not on the pages read)                                                                                                                                                        |
| Covers          | `https://covers.openlibrary.org/b/{key}/{value}-{size}.jpg` (sizes S, M, L), by cover ID, ISBN, OCLC, LCCN or OLID ([covers](https://openlibrary.org/dev/docs/api/covers))                             | Not covered by the pages read                                                                                                                                                                                                       |
| Display rules   | A link back "is appreciated"                                                                                                                                                                           | "Google attribution is required"; the "powered by Google" logo next to results; every result links to Google Books; "You may not reorder or otherwise alter the results" ([branding](https://developers.google.com/books/branding)) |
| Commercial use  | Not "as a backend for high-traffic commercial services"                                                                                                                                                | "You may not charge users any fee for the use of your application" without Google's agreement ([terms](https://developers.google.com/books/terms))                                                                                  |
| Data rights     | "The Internet Archive does not assert any new copyright or other proprietary rights over any of the material in the Open Library database" ([licensing](https://openlibrary.org/developers/licensing)) | The [Books API terms](https://developers.google.com/books/terms) and the [Google APIs Terms of Service](https://developers.google.com/terms) (the latter not read)                                                                  |

## Open Library: rules to respect

From the [developers page](https://openlibrary.org/developers/api) and the
[covers page](https://openlibrary.org/dev/docs/api/covers):

- Send a `User-Agent` with "(a) the name of your application and (b) your contact email or phone
  number", for example `User-Agent: MyLibraryApp (contact@example.org)`.
- "Cache responses whenever possible."
- Do not "Make hundreds of single-book requests (use search.json for batch results)".
- "Please **do not** use our APIs to bulk download metadata"; monthly dumps exist for that.
- Covers: "Please, **do not crawl our cover API**". Access "by ids other than CoverID and OLID" is
  limited to "100 requests/IP … for every 5 minutes", answered with `403 Forbidden` beyond that.
  Search results carry a cover ID (`cover_i`), so the app uses that form.
- A missing cover returns a blank image, or a `404` with `?default=false`.
- The search API's schema "is not guaranteed to be stable, but most common fields (e.g. title, IA
  ids, etc) should be safe to depend on" ([search](https://openlibrary.org/dev/docs/api/search)).

## Genres and subjects

Read on 2026-12-18, because the shelf can be sorted by genre.

- The search page's sample result has no subject or genre field, and the word "genre" does not
  appear on it ([search](https://openlibrary.org/dev/docs/api/search)). Its search scheme lists
  `subject`, `subject_key` and `number_of_pages_median` among its fields
  ([works.py](https://github.com/internetarchive/openlibrary/blob/b4afa14b0981ae1785c26c71908af99b879fa975/openlibrary/plugins/worksearch/schemes/works.py)).
  The Solr schema also defines `genre_key` and `genre_name`, which that search scheme does not list
  ([managed-schema.xml](https://github.com/internetarchive/openlibrary/blob/master/conf/solr/conf/managed-schema.xml)).
- A work record has `subjects`, `genres` and `literary_forms`. For
  [Fantastic Mr Fox](https://openlibrary.org/works/OL45804W.json), the first subjects are "Animals",
  "Hunger", "Open Library Staff Picks", "Juvenile fiction", "Children's stories, English", "Foxes",
  "Fiction", "Zorros", "Ficción juvenil" and "Tunnels"; `genres` holds only a tag key
  (`/tags/OL169T`), not a readable name.
- The [Subjects API](https://openlibrary.org/dev/docs/api/subjects) says: "This API is experimental.
  Please be aware that this may change in future."

**Conclusion**: subjects mix genres, themes, lists and languages, and the genre field is not
readable as is. A genre for the shelf needs a choice: set by the person, taken from the subjects, or
both. The developer chose both: the person picks the genre, and the subjects are offered as
suggestions ([spec 0003](../specs/0003-reading-list.md), [decision checklist](../project/decision-checklist.md)).

## Why the backend calls it

Chrome "silently drops" the `User-Agent` header from `fetch` requests
([MDN](https://developer.mozilla.org/en-US/docs/Glossary/Forbidden_request_header)), so a browser
cannot identify the app as Open Library asks. The API can, and it can also cache, apply a timeout,
and keep a copy of the books people add.

## Not verified

- Whether Open Library's search accepts an ISBN parameter: the search page does not document one.
- Google Books' quota figures and the general Google APIs terms (caching rules may be there).
- A licence for the cover images: the licensing page does not mention covers.
