# 0006. Auth0 for authentication, with Amazon Cognito as the exit path

- **Status:** Proposed
- **Date:** 2026-12-24

If accepted, this replaces one point of [ADR 0002](0002-rust-api-and-nextjs-frontend.md): "Authentication (argon2 passwords, OAuth with GitHub/Google, session cookies) is owned by the API". The rest of ADR 0002 still applies.

## Context

ReadBabel needs sign-up, login, social login, email verification and password reset. ADR 0002 planned to build these in the API. That is security-critical code which a small volunteer team would have to write, review and maintain, and it does nothing to set ReadBabel apart.

Other forces:

- **Cost.** The project is non-profit and donation-funded, so a fixed monthly bill for login is hard to justify.
- **Scale.** We expect to stay well below 25,000 monthly active users (MAU) for the foreseeable future.
- **Personal data.** The less we store about people, the less a leak can expose and the less we have to protect.
- **Self-hosting.** Anyone must be able to run ReadBabel, so a proprietary service cannot be a hard requirement.
- **Reversibility.** User accounts are costly to move, so the way out has to be planned from the start.

Options considered, with list prices in USD per month, before tax, checked in December 2026:

| Option | 20,000 MAU | 30,000 MAU | 50,000 MAU | Main drawback |
| --- | --- | --- | --- | --- |
| **Auth0** (Free, then B2C Essentials) | $0 | $2,100 | $3,500 | Steep price jump above 25,000 MAU |
| **Amazon Cognito Essentials** (Paris) | $150 | $300 | $600 | More setup work, ties us to AWS |
| **Built into the API** (ADR 0002) | No licence fee | No licence fee | No licence fee | We own all the security work |

Sources: [Auth0 pricing](https://auth0.com/pricing), [Amazon Cognito pricing](https://aws.amazon.com/cognito/pricing/). SMS and bulk email cost extra on Cognito.

## Decision

We will use **Auth0 on the Free plan** as the identity provider for the hosted version of ReadBabel. If we outgrow it, we intend to move to **Amazon Cognito** rather than pay for a higher Auth0 plan.

**Reading without an account**

- Anyone can browse the library and read published books without logging in. The API endpoints behind this are public, and guests' reading position is kept in their browser.
- An account is required only to contribute or to save something across devices: uploading, proofreading, voting, commenting and syncing reading progress.
- This keeps the library open. It also keeps costs down, because Auth0 [counts only users who authenticate during a calendar month](https://auth0.com/docs/troubleshoot/customer-support/operational-policies/billing-policy), so guests are not counted.

**Login and tokens**

- The web app sends users to Auth0's hosted login page and calls the API with an access token (`Authorization: Bearer`). The API never sees a password.
- The API accepts only JWT access tokens. It checks the signature against the provider's published keys (JWKS), the expected algorithm, the expiry, the issuer and the audience. ID tokens are rejected.

**Keeping the provider replaceable**

- The API relies on standard OpenID Connect and JWT behaviour, not on an Auth0 SDK. The issuer, JWKS URL and audience are configuration.
- Self-hosters can use another OpenID Connect provider that issues JWT access tokens, such as Keycloak. The local `docker compose` setup must work without an Auth0 account.
- ReadBabel has its own user ID. A separate table links it to one or more provider identities, each unique by `(issuer, subject)`. No other table stores a provider's user ID.

**Personal data**

- Auth0 manages accounts: email address, password, social logins, email verification and password reset.
- ReadBabel's database stores no email address, real name or password. For each user it holds the ReadBabel user ID, the link to the provider identity, and a public display name.
- The display name is chosen by the user and may be a pseudonym. It is stored in ReadBabel, not read from Auth0, because every translation version must show its author ([ADR 0004](0004-segment-based-data-model.md)) and CC BY-SA requires attribution ([ADR 0005](0005-licensing.md)). Versions, votes and comments refer to the ReadBabel user ID, so changing the display name updates the credit everywhere.
- If a feature needs an email address, such as notifications, the API reads it from Auth0 when needed and does not store it.
- Deleting an account deletes the Auth0 user, the identity link and private data such as reading progress. Published contributions stay, credited to an anonymous user.

**Permissions**

- Roles, permissions and reputation live in PostgreSQL and are checked by the API. Auth0 answers "who is this?"; ReadBabel answers "what may they do?". Auth0's role management is not included in the Free plan, and keeping roles ourselves means they do not have to be migrated.

**When to move**

- We review MAU every month. At **15,000 MAU** we write the ADR for the move and test it. At **20,000 MAU** we start migrating, which leaves a margin before the 25,000 limit.
- We also reconsider if Auth0 reduces the Free plan or removes a feature we depend on.

## Consequences

**Easier**

- Login costs nothing at our expected scale, and volunteers can work on the library, reader and translation features instead.
- We store no passwords or email addresses, so a leak of our database exposes much less about our users.
- Readers can use the library without giving us any account data.
- Role changes take effect immediately, without waiting for a new token.

**Harder**

- The hosted version depends on a proprietary third party. If Auth0 is down, nobody can log in. ReadBabel's own code stays fully open source.
- **GDPR still applies.** Using Auth0 reduces the personal data we hold, but does not remove our obligations. ReadBabel decides why and how the data is used, so it remains the controller, and Auth0 is its processor. A user ID linked to an Auth0 account is pseudonymised data, which is still personal data, and so are the contributions and reading progress attached to it. Before launch we must:
  - choose the Auth0 tenant's region and accept a data processing agreement;
  - publish a privacy policy that names Auth0;
  - handle requests to access, export and delete data, across both Auth0 and our database.
- Account deletion spans two systems, so it must be retried until both have completed.
- The Free plan is limited: 1 day of logs, 3 administrators, 1 tenant and community support only.
- We have not confirmed what Auth0 does when a Free tenant exceeds 25,000 MAU, so we treat the limit as hard.
- Self-hosters must run or choose an identity provider, which makes their setup heavier than the built-in login planned in ADR 0002.

**Cost of moving to Cognito**

- **Passwords:** there are two routes, and we would choose one in the migration ADR.
  - *Bulk import.* Cognito can [import users with existing password hashes](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-using-import-tool.html), including bcrypt. Auth0 provides hashes only [through a support ticket, and not on the Free plan](https://auth0.com/docs/troubleshoot/customer-support/manage-subscriptions/export-data), so this means paying for an Auth0 plan during the migration.
  - *Gradual migration.* A Cognito [Lambda trigger](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-lambda-migrate-user.html) can move each user at their next password login. Both providers run in parallel, and inactive users eventually have to reset their password.
- **Identities:** every user gets a new `(issuer, subject)`. Because we store no email addresses, we have to read them from both providers during the migration. We link the new identity to the existing account only when both report the same email as verified. Otherwise someone could take over another person's account.
- **API:** during the move it must accept two issuers. Cognito access tokens [have no `aud` claim by default](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-access-token.html), so for that issuer we check `client_id` and `token_use` instead.
- **Data:** books, translations, votes, roles and reputation are untouched, because they refer only to ReadBabel's own user ID.
