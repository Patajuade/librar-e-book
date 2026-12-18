# 0002 — Find a book

- Status: draft
- Phase: [Phase 6](../project/roadmap.md#phase-6--find-a-book)
- Decisions: [ADR 0008](../decisions/0008-open-library-book-source.md)
- Research: [book-apis.md](../research/book-apis.md)

## Goal

Add a book to my library without typing its details: find it in Open Library and pick it.

## User stories

- As a signed-in person, I search for a book by title or by author.
- I recognize the right book by its cover, title, authors and first publication year.
- I add it to my library as **To be read**, **Reading** or **Read**.
- I see which results are already in my library.

## Acceptance criteria

1. Given a signed-in person, when they search with words from a title or an author name, then the
   app shows matching books with cover, title, authors and first publication year.
2. Given a result without a cover, then the app shows a readable placeholder instead of a blank image.
3. The search shows the first results, and more on request.
4. The browser never calls Open Library's data API: it calls our API, which calls Open Library.
   Covers are displayed from `covers.openlibrary.org` by cover ID.
5. Our API sends a `User-Agent` with the app's name and a contact read from configuration, as
   [Open Library asks](https://openlibrary.org/developers/api).
6. Given a result, when the person adds it with a status, then it appears in their reading list
   with that status.
7. Given a book already in the person's library, then its result says so and cannot be added twice.
8. Given Open Library is slow or unreachable, then the search stops after a timeout with a clear
   message, and the rest of the app keeps working.
9. Text coming from Open Library is displayed as text, never interpreted as HTML.
10. The search page carries a visible link to Open Library.

## Out of scope

Search by ISBN or barcode, choosing an edition, a second catalog (Google Books), adding a book by
hand.

## Open questions

- Search as you type, or on submit?
- Should the search send the interface language? Open Library's `lang` parameter "influences but
  doesn't exclude search results" ([search API](https://openlibrary.org/dev/docs/api/search)).
- Search by ISBN: Open Library's search page does not document an `isbn` parameter
  ([search API](https://openlibrary.org/dev/docs/api/search)); to check if the need appears.
