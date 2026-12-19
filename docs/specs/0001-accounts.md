# 0001 — Accounts

- Status: draft
- Phase: [Phase 5](../project/roadmap.md#phase-5--accounts)
- Decisions: [ADR 0007](../decisions/0007-cookie-authentication-identity.md)

## Goal

Each person has their own library, reachable only by them.

## User stories

- As a visitor, I ask for an account, since sign-up is on request to start with.
- As the developer, I create an account for someone who asked.
- As a person with an account, I sign in and find my library as I left it.
- As a signed-in person, I sign out, for example on a shared computer.

## Acceptance criteria

1. Sign-up is **closed by default**. Given it is closed, when a visitor tries to sign up, then the app
   says that accounts are made on request, and the API refuses to create the account.
   A configuration setting opens it: the developer opens sign-up while the account is made, then
   closes it again, as in recip-e-book.
2. Given an account is being created on request, when the email and the password meet the rules,
   then the account exists and its owner can sign in.
3. Password rules follow the [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html):
   a minimum length (15 characters while there is no multi-factor authentication), a maximum length
   of at least 64 characters, all characters allowed (Unicode and spaces included), and **no**
   composition rule (no required digit, capital or symbol).
4. Given a sign-in attempt, when the email does not exist, the password is wrong, or the account is
   locked, then the message is the **same generic message** in every case.
5. Given a signed-in person, when they reload the page or come back later within the session's
   lifetime, then they are still signed in.
6. Given a signed-in person, when they sign out, then their session ends and the library pages lead
   to the sign-in page.
7. Given no session, when any library endpoint of the API is called, then it answers `401`.
8. Given two people, when one asks the API for a book entry of the other, then the API answers as if
   it did not exist (`404`), for reading, changing and deleting.
9. Given too many sign-in or sign-up attempts from one client in a short time, then the API answers
   `429` and the app asks to wait.
10. Given a signed-in person, when a state-changing request reaches the API from another site, then
    it is refused.
11. The session cookie is `HttpOnly` and `Secure`, and has a `SameSite` attribute.

## Out of scope

A form to request an account, email confirmation, password reset, two-factor authentication, passkeys, sign-in with an external
provider, account deletion.

## Open questions

- How long does a session last, and is there a "stay signed in" choice?
- Is 15 characters the minimum the developer wants? (OWASP allows 8 with multi-factor
  authentication, which is out of scope.)
- The limits of criterion 9 (attempts, time window) are set in Phase 5.
