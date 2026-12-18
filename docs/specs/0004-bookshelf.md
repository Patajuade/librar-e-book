# 0004 — The interactive bookshelf

- Status: draft
- Phase: [Phase 8](../project/roadmap.md#phase-8--the-interactive-bookshelf)

## Goal

See the books I have read the way I would on a real shelf, arrange them my way, and enjoy browsing
them.

## User stories

- As a signed-in person, I see the books I have read as spines standing on shelves.
- I arrange them by hand, by dragging them, or I sort them by author, by genre, by year of
  publication or by year read.
- I take a book from the shelf to see its details.
- I browse and arrange the shelf with a mouse, a finger or the keyboard.

## Acceptance criteria

1. The shelf shows only the books whose status is **Read**.
2. Each book is a **spine** showing its title and its authors. Open Library provides covers, not
   spine images: the app draws the spines.
3. Spines fill one shelf, then the next; the number of spines per shelf follows the screen width.
4. Given a pointer over a spine, or keyboard focus on it, then the book comes forward from the shelf
   (a 3D effect with CSS `perspective` and transforms,
   [MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_transforms/Using_CSS_transforms)).
5. The person chooses the order: **by hand**, **by author**, **by genre**, **by year of first
   publication** or **by year read** ([spec 0003](0003-reading-list.md)). The choice is kept when
   they come back.
6. Given the order "by hand", when the person drags a spine to another place, then it stays there,
   and the order is saved.
7. Everything dragging does can also be done **without dragging**: select a spine, then move it with
   controls (WCAG 2.2 success criterion 2.5.7, level AA: "All functionality that uses a dragging
   movement for operation can be achieved by a single pointer without dragging",
   [W3C](https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements.html)), and with the keyboard.
8. Sorting by author, genre or year does not erase the order by hand: choosing "by hand" again
   brings it back.
9. Given a spine, when the person clicks it or presses Enter, then a panel shows the cover (or a
   placeholder), title, authors, first publication year, date read, genre, a link to its Open Library page, and
   lets them change its status. Escape closes the panel and returns the focus to the spine.
10. With the keyboard, Tab reaches the shelf once, and the arrow keys move from spine to spine, as in
    the [WAI-ARIA grid pattern](https://www.w3.org/WAI/ARIA/apg/patterns/grid/).
11. A screen reader announces the shelf with a name, each spine with its title and authors, and the
    new position of a spine after a move.
12. Given the person's system asks for reduced motion
    ([`prefers-reduced-motion`](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion)),
    then nothing moves: changes are immediate.
13. Given no book read yet, then the shelf says so and links to the list and the search.

## Out of scope

Several shelves or rooms, other statuses on the shelf, sharing a shelf with others.

## Open questions

- **Spines**: how are their color and thickness chosen? Open Library's search schema has a
  `number_of_pages_median` field, which could set the thickness: to verify in Phase 8.
- When sorted by author, genre or year, does each group get its own shelf?
- The drag-and-drop library is chosen in Phase 8, with an ADR. The ARIA Authoring Practices have no
  drag-and-drop pattern ([patterns](https://www.w3.org/WAI/ARIA/apg/patterns/)).
