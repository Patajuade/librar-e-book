# 0003 — My reading list

- Status: draft
- Phase: [Phase 7](../project/roadmap.md#phase-7--my-reading-list)

## Goal

See all my books in a classic list and keep their status up to date.

## User stories

- As a signed-in person, I see all my books in a list.
- I show only the books **To be read**, **Reading** or **Read**.
- I move a book from one status to another.
- I give a book a genre, helped by suggestions.
- I remove a book from my library.

## Acceptance criteria

1. The list shows, for each book: cover, title, authors, status, genre and the date it was added.
2. Given a book without a cover, then the list shows a readable placeholder.
3. Given the list, when the person picks a status filter, then only the books with that status
   remain; "all" shows every book.
4. The filter is part of the page address: reloading the page or going back keeps it.
5. Given a book, when the person changes its status, then the list shows the new status at once;
   if saving fails, the previous status comes back with a message.
6. Each book entry keeps the date it was added and the date of its last status change.
7. Given a book becomes **Read**, then the date is recorded as the date it was read; the shelf sorts
   by it ([spec 0004](0004-bookshelf.md)).
8. Given a book, when the person sets its genre, then the app suggests the subjects Open Library
   gives for that book; the person picks one or types their own.
9. Given a book, when the person removes it and confirms, then it leaves the list and the shelf.
10. Given no book (or none for the chosen filter), then the list says so and links to the search.
11. Everything in the list works with the keyboard only, and on a phone screen.

## Out of scope

Ratings, notes, reading progress, sorting options for the list.

## Open questions

- Default order of the list (date added, title, author)?
- Books read before the app existed: can the person change the date read, or only the year?
- Moving a book from Read back to another status: is its date read kept or cleared?
