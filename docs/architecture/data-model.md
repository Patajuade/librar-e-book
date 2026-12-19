# Data model and API (draft)

A first draft to discuss, derived from the [specs](../specs/README.md). It becomes code in Phases 5
to 7; each phase may change it, and records why.

## Entities

```
Identity user (ASP.NET Core Identity tables)

Book (shared catalog: one row per Open Library work, shared by everyone)
├── Id                  Guid
├── OpenLibraryWorkKey  string, unique   ← the `key` of a search result, for example a "/works/…" key
├── Title               string
├── Authors             list of names    ← storage (JSON column or array) decided in Phase 6
├── FirstPublishYear    int?
├── CoverId             int?             ← the `cover_i` of a search result; no cover when null
├── NumberOfPages       int?             ← maybe, for the spine thickness (`number_of_pages_median`, to verify)
├── Subjects            list of strings  ← Open Library `subject`; only suggestions for the genre (to verify in Phase 6)
└── CreatedAt           DateTime (UTC)

LibraryEntry (one book in one person's library)
├── Id                  Guid
├── OwnerId             string           ← the Identity user's id
├── BookId              Guid → Book
├── Status              ToBeRead | Reading | Read  ← stored as text
├── Genre               string?          ← chosen or typed by the person; subjects are suggestions
├── ReadAt              DateTime? (UTC)  ← set when the status becomes Read; sorts the shelf "by year read"
├── ShelfPosition       ?                ← the order by hand on the shelf; type chosen in Phase 8
├── AddedAt             DateTime (UTC)
└── StatusChangedAt     DateTime (UTC)
    unique (OwnerId, BookId)
```

The search result fields (`key`, `title`, `author_name`, `first_publish_year`, `cover_i`) come from
the [Open Library search API](https://openlibrary.org/dev/docs/api/search), whose page warns that the
schema "is not guaranteed to be stable, but most common fields (e.g. title, IA ids, etc) should be
safe to depend on".

## Endpoints (draft, `/api` prefix)

| Method   | Path                     | Purpose                                                      | Spec |
| -------- | ------------------------ | ------------------------------------------------------------ | ---- |
| `GET`    | `/health`                | The API is up                                                | —    |
| —        | `/accounts/…`            | Sign up, sign in, sign out, current session (Phase 5)        | 0001 |
| `GET`    | `/books/search?q=&page=` | Search Open Library; each result says if it is in my library | 0002 |
| `GET`    | `/library?status=`       | My books, optionally one status                              | 0003 |
| `POST`   | `/library`               | Add a book with a status → `201 Created`                     | 0002 |
| `PATCH`  | `/library/{id}`          | Change the status or the genre → `204 No Content`            | 0003 |
| —        | `/library/…`             | Save the order by hand of the shelf (shape in Phase 8)       | 0004 |
| `DELETE` | `/library/{id}`          | Remove the book → `204 No Content`                           | 0003 |

## Open design points

- **Where the shelf's chosen sort is kept** (by hand, author, genre, year of publication, year
  read): in the browser, or with the account so it follows the person on every device. Decided in
  Phase 8.

- **Where the book's details come from when adding one**: the client could send them, but they
  would be untrusted. The API should get them from Open Library itself, from the work key; the
  exact call (Works API or search) is chosen in Phase 6 after reading the
  [Works API docs](https://openlibrary.org/dev/docs/restful_api).
- **Antiforgery on `DELETE`**: ASP.NET Core does not validate it automatically ("Other HTTP methods,
  such as DELETE, aren't validated automatically",
  [antiforgery](https://learn.microsoft.com/en-us/aspnet/core/security/anti-request-forgery?view=aspnetcore-10.0)).
  Phase 5 chooses one defense for every state-changing endpoint.
