---
status: accepted
date: 2026-12-18
decision-makers: the developer
---

# Open Library as the book catalog, called by the backend

## Context and Problem Statement

Nobody should type a book's title, authors or cover by hand: books come from an existing catalog.
Which one, and does the browser or the API call it?

The full comparison is in [book-apis.md](../research/book-apis.md). In short, as read on
2026-12-18:

- **Open Library** needs no key. It allows "1 request per second" for unidentified requests and "3
  requests per second" for requests with a `User-Agent` naming the app and a contact email or phone
  number. It asks to "Cache responses whenever possible", not to bulk download, and not to use it as
  a backend "for high-traffic commercial services"
  ([developers](https://openlibrary.org/developers/api)). Covers are served from
  `covers.openlibrary.org`; only access by keys other than the cover ID and OLID is limited to 100
  requests per IP every 5 minutes ([covers](https://openlibrary.org/dev/docs/api/covers)).
- **Google Books** needs an API key or a token for public data. Its branding rules require the
  "powered by Google" logo next to results, a link from every result to Google Books, and say "You
  may not reorder or otherwise alter the results"
  ([using the API](https://developers.google.com/books/docs/v1/using),
  [branding](https://developers.google.com/books/branding)).
- In a browser, Chrome "silently drops" the `User-Agent` header from `fetch` requests
  ([MDN](https://developer.mozilla.org/en-US/docs/Glossary/Forbidden_request_header)): only a
  server can identify the app as Open Library asks.

## Decision Drivers

- Respect each API's rules.
- No secret in the browser.
- The reading list must keep working when the catalog is slow or down.
- Learn to call an external API from .NET (a professional classic).

## Considered Options

1. Open Library, called by the API.
2. Open Library, called by the browser.
3. Google Books, called by the API.
4. Both catalogs from the start.

## Decision Outcome

Chosen option: "1", because Open Library needs no key, lets us identify the app as its rules ask,
and leaves the results free to filter and display our way.

- The API calls Open Library with a `User-Agent` built from configuration (the contact is never in
  the code), applies a timeout, and caches search results for a short time.
- When a person adds a book, the API stores the few fields the app needs (Open Library work key,
  title, authors, first publication year, cover ID) in its own catalog table: the reading list never
  depends on Open Library being up.
- Covers are shown from `covers.openlibrary.org` by cover ID, which is not rate-limited and is the
  documented way to display covers on a website.

### Consequences

- Good, because the browser only talks to our API (one origin).
- Good, because the developer learns `HttpClient`, timeouts, caching and testing against a fake API.
- Bad, because Open Library data is community-edited: some books lack covers or have odd metadata.
  The UI needs a no-cover state.
- Bad, because a busy app could hit the rate limit; the cache and the stored catalog keep the calls
  low. To watch, not to solve now.

### Confirmation

Spec 0002's acceptance criteria, tested against a fake Open Library server; a test checks the
outgoing `User-Agent`.

## More Information

- Open Library's licensing page: "The Internet Archive does not assert any new copyright or other
  proprietary rights over any of the material in the Open Library database"
  ([licensing](https://openlibrary.org/developers/licensing)). A courtesy link back to Open
  Library "is appreciated" ([covers](https://openlibrary.org/dev/docs/api/covers)): the spec adds
  one.
- Google Books stays an idea for later, for books Open Library lacks.
