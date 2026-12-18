---
status: accepted
date: 2026-12-18
decision-makers: the developer
---

# English and French with react-i18next and ASP.NET Core localization

## Context and Problem Statement

The developer decided on 2026-12-18 that the interface is in English and French. The language must
switch without reloading the page, and the API's own messages (validation errors) must follow it.
Book data from Open Library is not translated. Which tools do we use?

Facts, as read on 2026-12-18:

- **react-i18next** "connects i18next to React: useTranslation and Trans in your components, the
  same translation files and t() as everywhere else" ([i18next](https://www.i18next.com/react)).
  Translations can be inline or loaded at run time from `public/locales/<language>/translation.json`
  with `i18next-http-backend`. The `useTranslation` hook "renders it again when the language
  changes" ([hook](https://www.i18next.com/react/latest/usetranslation-hook)). With a declaration
  file, "a typo or a missing value for a placeholder fails at compile time"
  ([TypeScript](https://www.i18next.com/overview/typescript)). `i18next-cli` extracts texts and
  writes the types. Plurals follow `Intl.PluralRules`; the page warns that current CLDR data adds a
  `many` form in French ([plurals](https://www.i18next.com/translation-function/plurals)).
  i18next 27.2.15 is the latest release; the react-i18next version could not be read (npm answered
  403, GitHub lists no release).
- **Lingui** is "a lightweight, open-source internationalization (i18n) library", with
  "compile-time macros and a CLI for message extraction" ([lingui.dev](https://lingui.dev/)).
  The source text is written in the code (`<Trans>Message Inbox</Trans>`), then `lingui extract`
  and `lingui compile` build the catalogs, PO files by default; a Vite plugin "compiles catalogs on
  the fly". Messages use ICU MessageFormat. Latest release 6.13.0 (2026-12-11,
  [releases](https://github.com/lingui/js-lingui/releases)).
- **react-intl** (FormatJS): "All apps using React Intl must use the `<IntlProvider>` component";
  messages use the ICU syntax; `@formatjs/cli` extracts them; it "requires TypeScript 5.4 or newer"
  ([react-intl](https://formatjs.github.io/docs/react-intl/)). Runtime switching is not covered on
  the page read; the version could not be read.
- **ASP.NET Core** "provides services and middleware for localizing into different languages and
  cultures". `UseRequestLocalization` picks the culture from the query string, a cookie, then the
  `Accept-Language` header; translated strings live in `.resx` files, read through
  `IStringLocalizer` ([localization](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/localization?view=aspnetcore-10.0)).
- recip-e-book translated its Angular app at run time with JSON files (Transloco), and its API with
  `RequestLocalization` and `.resx` files, the app sending `Accept-Language`.

## Decision Drivers

- Switch the language without reloading.
- Catch a missing or misspelled translation key before it reaches the screen.
- Few build steps to learn on top of React, Vite and Nx.

## Considered Options

1. react-i18next with JSON translation files, and ASP.NET Core request localization.
2. Lingui, and ASP.NET Core request localization.
3. react-intl, and ASP.NET Core request localization.

## Decision Outcome

Chosen option: "1", because its JSON files load at run time without a compile step, its hook
re-renders on a language switch, its typed keys turn a typo into a compile error, and its model is
the one that worked in recip-e-book (Transloco, JSON, keys). The API follows the same approach as
recip-e-book: the app sends `Accept-Language`, the API answers in English or French.

### Consequences

- Good, because the developer meets the most common pattern (keys in the code, one JSON file per
  language) with a short setup.
- Bad, because the code holds keys, not the English text: reading a component needs the JSON file
  next to it. Lingui avoids that, at the cost of macros and a compile step.
- Bad, because French plurals need care (the `many` form above).
- To verify in Phase 4: the react-i18next version and its React 19 support.

### Confirmation

A CI check fails when a key is missing in one language (tool chosen in Phase 4). `AGENTS.md`
requires both translations for every new text.

## Pros and Cons of the Options

### Lingui

- Good, because the source text stays in the code, and extraction keeps the catalogs in sync.
- Bad, because macros and a compile step add tooling to learn and to configure in Nx.

### react-intl

- Good, because ICU messages are a standard across languages and platforms.
- Bad, because the pages read do not cover runtime switching, and its version could not be checked.
