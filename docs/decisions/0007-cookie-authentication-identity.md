---
status: accepted
date: 2026-12-18
decision-makers: the developer
---

# Cookie authentication with ASP.NET Core Identity

## Context and Problem Statement

Each person must sign up, sign in and see only their own books. How does the React app
authenticate against the C# API?

Facts, as read on 2026-12-18:

- "For apps that don't share logins with other apps, the simplest way to quickly secure an app is to
  use the built-in ASP.NET Core Identity provider", and "Cookies are preferred over tokens for both
  security and simplicity"
  ([choose an identity solution](https://learn.microsoft.com/en-us/aspnet/core/security/how-to-choose-identity-solution?view=aspnetcore-10.0)).
- For single-page apps: "We recommend using cookies for browser-based applications", because "the
  browser automatically handles them without exposing them to JavaScript". The token option "isn't
  intended to be a full-featured identity service provider or token server", and its tokens "aren't
  standard JSON Web Tokens (JWTs)"
  ([Identity for SPAs](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/identity-api-authorization?view=aspnetcore-10.0)).
  `MapIdentityApi` adds `/register`, `/login`, `/refresh`, `/confirmEmail`,
  `/resendConfirmationEmail`, `/forgotPassword`, `/resetPassword`, `/manage/2fa` and `/manage/info`
  (no sign-out endpoint in that list).
- Cookies bring CSRF: "CSRF attacks are possible against web apps that use cookies for
  authentication". `SameSite=Lax` is the default "in ASP.NET Core cookie authentication", and
  "combining `SameSite` cookies with ASP.NET Core antiforgery tokens provides the most comprehensive
  protection". Minimal APIs validate antiforgery tokens automatically only for endpoints "that
  accept form data"; for SPAs the page shows the token sent in a request header
  ([antiforgery, .NET 10](https://learn.microsoft.com/en-us/aspnet/core/security/anti-request-forgery?view=aspnetcore-10.0)).
- ASP.NET Core 11 adds a CSRF middleware, on by default, that checks the `Sec-Fetch-Site` and
  `Origin` headers, but only for endpoints that require antiforgery validation (form binding, Blazor
  SSR, `[RequireAntiforgeryToken]`)
  ([antiforgery, .NET 11](https://learn.microsoft.com/en-us/aspnet/core/security/anti-request-forgery?view=aspnetcore-11.0)).
  This project runs .NET 10 ([ADR 0005](0005-dotnet-version.md)), so this middleware is not
  available; either way, a JSON API needs an explicit choice.
- OWASP: no password composition rules; "If MFA is not enabled passwords shorter than 15 characters
  are considered to be weak"; one generic error message at sign-in
  ([Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)).

## Decision Drivers

- Security by default, with the platform's documented mechanisms.
- Learn the ASP.NET Core security model (cookies, CSRF, rate limiting) with a React client.
- No external service to depend on for the MVP.

## Considered Options

1. ASP.NET Core Identity with an authentication cookie, the app and the API on the same origin.
2. ASP.NET Core Identity's bearer tokens, stored by the React app.
3. An external OpenID Connect provider (Microsoft Entra ID or another).

## Decision Outcome

Chosen option: "1", because it is what Microsoft recommends for a browser app that does not share
its logins, keeps the session out of JavaScript's reach, and needs no external service.

Two details are decided in Phase 5, after reading the .NET 10 version of the docs:

- the endpoints: `MapIdentityApi` with cookies, or our own endpoints with `SignInManager` as in
  recip-e-book;
- the CSRF defense for the JSON endpoints: an antiforgery token sent in a header, or a check of
  the Fetch Metadata headers as the
  [OWASP CSRF Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
  describes.

### Consequences

- Good, because the session cookie is `HttpOnly`: a script injected in the page cannot read it.
- Bad, because cookies need a CSRF defense, tested like any other feature.
- Bad, because there is no single sign-on with other apps; not needed.

### Confirmation

Spec 0001's acceptance criteria, each covered by an integration test, including a cross-site
request that must be refused.

## Pros and Cons of the Options

### Bearer tokens in the React app

- Good, because no CSRF through cookies.
- Bad, because "you are responsible for ensuring the tokens are kept secure", and a token readable
  by JavaScript is exposed to cross-site scripting.

### External OpenID Connect provider

- Good, because it is common in companies, with single sign-on and managed security.
- Bad, because it adds a service, its configuration and its costs to a learning MVP. A good topic
  for later.

## More Information

ASP.NET Core Identity supports passkeys since .NET 10
([passkeys](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/passkeys/?view=aspnetcore-10.0)):
listed in the roadmap ideas.
