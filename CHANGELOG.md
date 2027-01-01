# Changelog

All notable changes to this project are documented in this file.

Changes are organized into the following categories:

- **Added:** New features or functionality introduced to the project.
- **Changed:** Modifications to existing functionality that do not add new features.
- **Fixed:** Bug fixes that resolve issues or correct unintended behavior.
- **Removed:** Features or components that have been removed from the project.

## [Unreleased]

- Changes for the next release are available in development branches.

## [v2.1.2] - 2027-01-01

> [!NOTE]
> A security update. No route or response changes, and existing sessions stay valid. See
> [issue #34](https://github.com/dileepadev/api-dileepa-dev/issues/34).

### Changed - v2.1.2

- PyMongo 4.17.0 → 4.20.3. It needs MongoDB 4.4 or later.

### Fixed - v2.1.2

- Security advisories in five locked packages: PyJWT 2.13.0 → 2.15.1, PyMongo 4.17.0 → 4.20.3,
  urllib3 2.7.0 → 2.8.1, dnspython 2.8.0 → 2.9.2 and certifi 2026.7.22 → 2026.11.20.
- The checklist links in the pull request template open from a pull request.

## [v2.1.1] - 2026-12-31

> [!NOTE]
> The API reference moves to the monochrome brand. No route or response changes, and production does
> not serve the reference. See
> [issue #32](https://github.com/dileepadev/api-dileepa-dev/issues/32).

### Fixed - v2.1.1

- The `/docs` theme uses the v2.1.0 brand: the accent is the text colour in both themes, headings are
  medium weight, and running text has its own contrast step. It still used the emerald accent.

## [v2.1.0] - 2026-11-03

> [!NOTE]
> Aligns the version with the rest of the platform, which ships the monochrome brand as v2.1.0,
> and adds one read-only route. Nothing existing changes, and there are no new dependencies.

### Added - v2.1.0

- `GET /stats`: a public count of everything published: posts, projects, events, videos, experience,
  education, tools, communities, pillars, speaking topics and visible comments, with a one-minute
  `Cache-Control`. Drafts and hidden comments are never counted (refs #29).

### Changed - v2.1.0

- Set the version to `2.1.0`, so `/version` and the OpenAPI document report it (refs #29).

## [v2.0.0] - 2026-09-01

> [!IMPORTANT]
>
> ### 2.0.0
>
> Security work is not a category of its own. A hardening measure is something
> **Added**, and a vulnerability closed is something **Fixed** — both appear as a
> `Security` subsection inside the category they belong to, so a reader scanning
> for what changed finds them in place rather than in a parallel list. Anything
> deprecated is recorded under **Removed**, next to what it will become.
>
> The backend moves from NestJS 11 on Vercel serverless to FastAPI on Python 3.13,
> hosted on FastAPI Cloud, and gains two new resources. The NestJS application has
> been removed from the repository: the Vercel deployment was paused before the
> cutover, which left no fallback to preserve and no reason to keep the tree.
>
> The cutover is complete. `https://api.dileepa.dev` is served by FastAPI Cloud
> against the `production` database, and the health check is
> [`/health`](https://api.dileepa.dev/health).
>
> This is a single cutover rather than a staged one, which is why nothing here is
> carried behind a deprecation: the v1 paths that are gone return `404` from the
> moment this ships, and the consumers move with it. Existing credentials keep
> working — the JWT algorithm, secret and claim names are unchanged, and Node
> `bcrypt` hashes verify as-is and are rewritten to argon2id on the next sign-in,
> so **no password reset is required**.

### Added - v2.0.0

#### Added: Endpoints, models and platform

- **A startup banner naming the environment and the database it selected.** Printed on every
  boot, because the FastAPI CLI's own line is a standing trap: `uv run fastapi run` announces
  "Starting FastAPI in production mode" while holding whatever `ENVIRONMENT` selected, which on a
  laptop is `development`. The two words mean unrelated things — the CLI is describing the server
  (no reload), not the configuration — and read together they say the opposite of the truth.
  Outside production the banner contradicts that line in as many words rather than leaving a
  reader to infer it; in production it says writes are live. The database is shown through
  `database_label`, so the banner carries the host and name and never the password, which matters
  because it goes to stdout and stdout goes to the deployment's log collector.
- **`GET /status`** — which deployment a signed-in session is actually talking to: environment,
  version, and the database with credentials stripped. Admin only, and registered in **every**
  environment, unlike `/maintenance/*` — a session pointed at `api.dileepa.dev` has to say
  "production" here just as plainly as one pointed at a laptop says "development", which is the
  one thing `/version` (public, and deliberately thin) cannot say for free: it does not carry the
  database, since naming the Atlas cluster to an anonymous caller is not the same thing as naming
  it to a signed-in admin.
- **`GET`/`POST /maintenance/database` — copy production into the development database, or empty
  it.** So a developer can work against real content without touching it. **Not registered in
  production**: `app/main.py` does not include the router when `ENVIRONMENT=production`, so on
  `api.dileepa.dev` all three routes are a `404` rather than a `403` — they are not there to
  refuse. Four more guards behind that one: every handler re-checks the environment,
  `SOURCE_MONGODB_URI` must be set, source and target must differ (compared on their
  credential-free `host/database` labels, so two spellings of one cluster cannot pass as two),
  and the caller must send the target database's own name back as `confirm`.

  The direction cannot invert, because the target is never chosen: it is the connection the
  process already opened from `MONGODB_URI`, and the only one anything here writes through. The
  source is opened per request, read from, and closed. `users` is never copied — it holds the
  password hash the admin signs in with, and replacing it would change the credentials of the
  environment you are standing in, mid-session.

  `SOURCE_MONGODB_URI` should name an Atlas user with `read` on production and nothing else,
  which makes the worst outcome of every guard failing at once a failed write. Production
  refuses to start with the variable set at all.

- **`scripts/seed_projects.py`** — the initial `projects` set, written once and then owned by the
  admin like every other collection. `/projects` was net-new in v2.0.0 and shipped empty, so the
  site served its empty state. Idempotent by `slug`: an existing project is updated in place,
  keeping its `_id`, its `createdAt` and any ordering the admin has since given it, so a second
  run repairs drift rather than duplicating. Every record is validated through `ProjectCreate`
  before the database is opened, and `status` is read off what is actually committed to each
  repository rather than written to flatter — three of the seven are a README and a licence, and
  they say `concept`.
- FastAPI 0.141.x application under `app/`, on Python 3.13 managed with `uv`.
  Ruff for lint and format, mypy in strict mode, pytest with httpx for tests.
- Async MongoDB access through PyMongo's async driver, against the same cluster
  and the same collections. Nothing is re-seeded.
- **`/projects`** — full model with slug, status, period, stack, gallery,
  metrics and SEO, plus CRUD and filters. Net-new; nothing existed before.
- **Blog engagement** — `GET /blogs/{slug}/engagement`, `POST /blogs/{slug}/views`
  and `POST /blogs/{slug}/reactions`. Views de-duplicate per reader per 24 hours
  through a unique index and a TTL on `blog_views`, not through a check in the
  handler: a read-then-write lets two concurrent requests both conclude they are
  the first, which is exactly how a view counter loses counts. Four reactions,
  one per reader, changeable and clearable.
- **Blog comments** — `GET`/`POST /blogs/{slug}/comments`, one level of replies,
  and `POST /blogs/{slug}/comments/{id}/reactions` carrying the same four
  reactions. Comments are visible the moment they are posted; there is no
  approval queue, so the defences are at the door — `RATE_LIMIT_COMMENT`, length
  bounds, a honeypot that answers 201 and stores nothing, and a depth cap that
  re-parents rather than rejects.
- **Comment moderation** — `GET`/`POST`/`PATCH`/`DELETE /comments`, admin-only on
  every route including the list. `PublicComment` has no field for an email
  address and so cannot serialise one; the admin-only `Comment` does. Two classes
  rather than one with a flag, because a field that is sometimes secret is a
  field that eventually gets returned by accident.
- `description` on videos. Optional: every row that predates the field has
  nothing to put in it, and a required field would fail validation on read.
- `?hasPhotos=` on `/events`, for the main site's event gallery. Expressed as a
  query rather than a fetch-and-filter, so `total` stays truthful and the
  gallery can be paged.
- `location` on the about record — free text, rendered beside the portrait as
  `"{title} · {location}"`.
- `GET /health` and `GET /version`. `/health` returns 503 when MongoDB is
  unreachable, so an uptime check does not have to read the body.
- `POST /auth/refresh` and `GET /auth/profile`, with refresh tokens alongside
  the existing access tokens.
- `PATCH /{resource}/order` on every collection, for bulk reordering. Without it
  a drag-and-drop in the admin costs one request per row.
- **`GET /api-links`** — the API's own endpoint catalogue, so the admin dashboard can list every
  route with its method, auth requirement and summary without a hand-maintained copy that drifts.
  Derived from the live dependency graph by `app/core/routes.py`, which is what makes it accurate:
  the same read that labels a route `admin` is the one the router enforces, so a route cannot
  advertise one thing and do another. Admin-only, and not read by the public website.
- Contract tests that assert every v1.2.0 route is either still served or
  recorded as deliberately dropped with a reason.
- **A `.http` request file per module** under [`http/`](http), for the VS Code REST Client
  extension — every endpoint with a worked example, including the failure cases. Checked by
  `tests/test_http_files.py`, which fails when a file names a route the app does not serve, so
  they cannot rot into a set of requests that quietly stopped matching the API.
- **`scripts/migrate_events_v1_to_v2.py`** — rewrites the v1 `events` documents
  into the v2 shape **in place**, keeping each `_id`, after copying every
  original to `events_v1_backup`. Idempotent: a row already in the v2 shape is
  recognised and skipped, so a failed run is simply re-run. Restoring is
  `db.events_v1_backup.aggregate([{ $out: "events" }])`.
- **`commentCount` on every blog post.** Denormalised so the blog index can show
  "12 comments" without reading a single thread -- computing it on read is exactly
  what the field exists to avoid. Maintained with `$inc` on the four paths that
  can change it: a public post, an owner reply, a publish/unpublish, and a
  delete. Replies count, because a reply is a comment; a honeypot hit does not,
  because nothing was stored; and hiding a comment then deleting it subtracts
  once, not twice. `scripts/reconcile_comment_counts.py` recomputes the number
  from the comments themselves, which is both the backfill for posts that
  predate the field and the repair for any future drift.
- **Deployed on FastAPI Cloud**, replacing Vercel serverless. `pyproject.toml`
  declares the entrypoint under `[tool.fastapi]`;
  [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) deploys with a
  token on every push to `main`, which is the release branch, and on
  `workflow_dispatch` for the case a commit cannot cover — configuration lives
  in FastAPI Cloud, so a `fastapi cloud env set` needs a redeploy and produces
  nothing to trigger one. A `concurrency` group serialises deploys, because one
  app and one environment means two runs would race on the same target. The
  workflow carried a typed confirmation through the cutover, when the deploy was
  one-way with nothing behind it; that gate is gone now the cutover is verified.
  The GitHub deployment environment is named `production`, and that is the only
  environment name used.
- **`.github/agents/pr-preparer.agent.md`** — a GitHub Copilot custom agent that
  prepares and opens pull requests against whatever conventions a repository
  actually documents, refusing to open one that carries secrets, debris or
  failing checks. It never merges and never bypasses branch protection.
- **`GET /pillars`** — the six cards in the website's About section (AI engineering, open source,
  public speaking, technical writing, technical videos, community building), as an ordered,
  publishable collection with full CRUD. They were a constant compiled into
  `dileepa-dev/lib/constants.ts`, which made rewording a card a pull request and a deploy. `icon`
  is a closed set rather than free text — the site resolves the name to an imported component, so
  a name it does not know would render a card with no icon and nothing anywhere to say why.
- **`GET /speaking-topics`** — the talk and workshop themes on the website's speaker kit at
  `/profile`, same shape and same reasoning as `pillars`. Hyphenated on the wire, `speaking_topics`
  in Mongo: a URL is not the place to read snake_case, and the collection sits beside `blog_views`
  and `comment_reactions`.
- **`shortBio` and `fullBio` on the about record.** The two pre-approved speaker biographies the
  media kit hands an event organiser, at the two lengths an announcement and a conference agenda
  want. They are fields on `about` rather than a resource of their own because they describe the
  same person that record already names — a bio that disagreed with the title beside it would be
  worse than either. Both optional on the way out, so a record written before they existed reads
  as `null` rather than a `500`.

#### Added: Security

- **Both workflows declare least-privilege `permissions`.** `ci.yml` and
  `deploy.yml` each request `contents: read` rather than inheriting whatever the
  repository default happens to be. A deploy authenticates to FastAPI Cloud with
  its own token and needs no write access to the repository at all.
- **Eight security headers on every response** — Content-Security-Policy
  (`default-src 'none'`), HSTS, `X-Content-Type-Options`, `X-Frame-Options`,
  `Referrer-Policy`, `Permissions-Policy`, and both Cross-Origin-Opener and
  Cross-Origin-Resource policies. Verified against the live domain, not asserted.
- **CORS is an allowlist, never a wildcard.** Startup refuses to boot on a
  wildcard `CORS_ORIGINS` in production. An unlisted origin receives no
  `Access-Control-Allow-Origin` header at all.
- **Rate limiting is enforced through a router-aware middleware.** The stock
  SlowAPI middleware fails open on FastAPI 0.141, because `include_router` leaves
  routers nested and the middleware finds no endpoint to read a limit from —
  which silently disables the limit rather than reporting an error.
- **Startup refuses a misconfigured production.** A placeholder `JWT_SECRET`, a
  localhost `MONGODB_URI`, a wildcard `CORS_ORIGINS` or an empty
  `BLOG_SYNC_API_KEY` each abort the boot rather than serve traffic.
- **Errors never carry internals.** The envelope is `{ error: { code, message,
details } }` on every path; no stack trace, driver message or query reaches a
  client. Sign-in failures do not distinguish an unknown address from a wrong
  password.
- **The API reference and its spec are unregistered in production**, so neither
  `/docs` nor `/api-json` exists to be found.
- **No secret is committed.** No `.env` file is tracked or has ever been in this
  repository's history; the `.example` templates carry placeholders only, and
  both workflows read `${{ secrets.* }}`.
- **Contact submissions saved to database.** In addition to dispatching an email notification via Resend, `POST /contact` now persists incoming contact form messages (`name`, `email`, `subject`, and `message`) to the MongoDB `contacts` collection.

### Changed - v2.0.0

- **Collection endpoints return an envelope**, `{ items, total, limit, offset }`,
  rather than a bare array. One shape on every resource.
- **An empty collection is `200` with an empty list**, not `404`. v1 threw
  `NotFoundException` when a list came back empty, which made an empty section
  indistinguishable from a broken endpoint.
- **Errors return `{ error: { code, message, details } }`** on every endpoint,
  replacing `{ statusCode, timestamp, path, message }`. `code` is stable and
  machine-readable; `message` is written to be shown to a person.
- **Records expose `id`, not `_id`**, and never `__v`.
- **`index` is now `order`.** Same meaning — priority, higher sorts first — and
  the API reads either name, so it is correct against an unmigrated database.
  `scripts/migrate_v1_documents.py` performs the rename.
- **`/events` is reshaped, not replaced.** It keeps its path and its collection
  name and gains speakers, photos, recordings, slides, links, tags, a slug and
  structured timezone-aware datetimes. v1 carried seven flat fields — title, a
  free-text `date`, location, format, description, url, index — and none of the
  rest.

  An earlier draft of this migration renamed the resource to `sessions`, on the
  reasoning that a talk is a session _at_ an event. That is reverted. The site,
  the admin and the person writing the records all say "event", `/events` was
  already a published URL, and a name nobody uses is a name that gets mistyped.

  `status` is **derived** from `startAt` rather than stored, so an event that has
  happened says so without anyone editing it. An explicit `cancelled` is
  respected — time passing does not un-cancel an event.

- **Blog posts carry a relative `path` and a composed `canonicalUrl`** instead
  of an absolute `link` on `blog.dileepa.dev`, a real `publishedDate` datetime
  instead of a date string, and `description` instead of `excerpt`. The old values
  were kept under a `legacy` field during the migration and are dropped in this
  release -- see _Removed_.
- **Blog banners are retired.** Posts carry no image of their own; anything a
  post shows is an ordinary Markdown image in the body pointing at a URL. The
  `banner` field **stays on the model** — removing a field from a response is
  breaking for every consumer that reads it, and buys nothing — and is written
  by nothing. `scripts/migrate_blog_urls.py` clears it.
- `POST /blogs/sync` accepts a relative `path`, derives visibility from the
  front matter's `draft` rather than accepting `published` directly, and no
  longer accepts a banner.
- Password hashes are verified with `pwdlib` rather than `passlib`, which has
  been unmaintained since 2020 and breaks against bcrypt 4.1 and later. Existing
  Node `bcrypt` hashes validate unchanged and are rewritten to argon2id on the
  next successful sign-in. **No password reset is required.**
- **The API reference is rendered by [Scalar](https://scalar.com/) at `/docs`**, replacing
  Swagger UI and ReDoc, which are both switched off. In production neither the
  page nor the OpenAPI JSON at `/api-json` is registered, so the reference
  cannot be reached and the spec it reads is not served — the v1 posture, kept.
  `/docs` is served with its own Content-Security-Policy naming exactly the origins it needs —
  the Scalar CDN and the two Google Fonts hosts; the rest of the API keeps `default-src 'none'`.
- `GET /` returns `{ name, version, docs, website }` rather than the string
  `Hello World!`. `docs` is null in production rather than a dead link.

### Fixed - v2.0.0

#### Fixed: Correctness and behaviour

- **Every lookup that missed by slug cost two identical database round trips.** `find_or_404`
  carried a follow-up branch whose condition tested `document is None` twice and which, when it
  was reachable at all, re-ran exactly the query the `elif` above it had just run. It could never
  find anything the first attempt had not, since an identifier is either an ObjectId or a slug and
  the branch excluded the ObjectId case. Removed; behaviour is unchanged and a 404 by slug is now
  one query.
- **The deployment documentation matches the platform.** FastAPI Cloud has no preview or
  per-pull-request environments, and its GitHub integration deploys the default branch only —
  both verified against its documentation rather than assumed. The roadmap had carried "stand
  FastAPI up alongside NestJS on a preview deployment" as a step the platform cannot perform.
  What replaced it was the app's own `*.fastapicloud.dev` URL, which serves the new build
  against the production database and is where the deployment was verified before the domain
  moved. The staged-DNS half of that plan did not survive contact: Vercel was paused before the
  cutover, so there was never an old version still carrying traffic to compare against or fall
  back to. `README.md` carries the ordered cutover and its outcome.
- **The API reference is themed against the brand tokens.** `app/core/scalar_theme.py` maps the
  canonical sheet onto Scalar's `--scalar-*` names: Emerald Bright on Carbon and Emerald Deep on
  Paper, declared per theme because the guide names each on the wrong ground as a hard failure;
  Manrope and JetBrains Mono in place of Scalar's Inter pair. The docs
  Content-Security-Policy names the two Google Fonts origins rather than being relaxed to admit
  them.

#### Fixed: Security

- **The strictest rate limits were the only ones that could be bypassed entirely.** A
  `@limiter.limit` decorator is checked _inside_ the endpoint, and FastAPI validates the request
  body _before_ calling it — so a malformed body was answered with a `422` having consumed no
  budget and triggered no check. slowapi also exempts a decorated route from the middleware's
  default limit, on the reasoning that the decorator has it covered. Together those left
  `POST /contact` (`3/minute`) and the comment routes (`6/minute`) — the two endpoints singled out
  for the tightest limits — as the only ones in the API with **no limit at all** on invalid input,
  while every ordinary route stayed capped at `RATE_LIMIT_DEFAULT`.

  `_exempt_from_default` keeps slowapi's first two exemptions (unresolvable handler, explicit
  `@limiter.exempt`) and drops the third, so a decorated route now also carries the default limit.
  The two are separate buckets of different sizes: the tighter decorator limit still governs
  anything that reaches the handler, so nothing changes for a legitimate caller. Verified against
  a running server — flooding `/contact` with invalid bodies now returns `429` at the default
  limit, where before it returned `422` indefinitely.

- **A disabled account could be identified without knowing its password.** `_authenticate`
  returned `account_disabled` before verifying the password, so the distinct error code answered
  "is this address registered here?" for anyone who asked — the exact question the shared
  `invalid_credentials` message and the timing equalisation on a missing user exist to refuse.
  The status check now runs after verification: a wrong password on a disabled account is
  indistinguishable from a wrong password anywhere else, and the owner still gets the specific
  message once they have proved the account is theirs.
- **Comment moderation now requires the `admin` role, not merely a valid token.** The four
  routes under `/comments` took `CurrentUser`, which asks only that a token verifies, while
  every other write path in the API asks for `admin`. The gap was reachable: accounts are seeded
  with `scripts/create_user.py`, whose `--role` is repeatable and accepts anything, so a
  non-admin account is a thing that can exist. What it reached matters — `GET /comments` returns
  the admin-only `Comment`, which carries the commenter's email address and the salted `key`
  that groups their comments across posts, and `POST /comments` writes a reply carrying
  `authorIsOwner`, the badge readers use to tell the site's own voice from a visitor's. The
  module docstring and this changelog both already described these routes as admin-only; the
  code is what disagreed. `app/core/routes.py` reads the same dependency graph to label the
  endpoint catalogue the admin dashboard renders, so all four also advertised themselves as
  `auth=public` on every admin screen. Both are corrected by the one change.
  `tests/test_comments.py` pins a non-admin token at `403` on the list, the edit, the delete and
  the author reply.
- **An oversized upload is rejected without being read into memory first.** `POST /uploads`
  checked the size limit after `await file.read()`, which materialises the whole body — so a
  caller sending a multi-gigabyte file exhausted the process rather than receiving a `400`. The
  read is now bounded to one byte past the limit, and the deployment target runs in 512 MB, which
  is what made this worth fixing rather than noting. `tests/test_services.py` fails if an
  unbounded read comes back.

### Removed - v2.0.0

- **The NestJS application.** `src/`, `test/`, `package.json`,
  `package-lock.json`, `nest-cli.json`, `tsconfig*.json`, `eslint.config.mjs`
  and `.prettierrc` — 95 files. This repository is a single Python project
  with a single toolchain. The v1 route table lives on in
  `tests/contract/test_v1_parity.py`, hardcoded rather than derived from the
  deleted sources, so parity coverage is unaffected.
- **The `legacy` field on blog rows.** It held the v1 `link`, `bannerUrl`, `date`
  and `excerpt` so the URL rewrite stayed reversible for one release. That
  release is this one: the rewrite is verified in production, every post is
  canonical on `dileepa.dev`, and the field is gone from the model and from
  every stored row. The values were copied into `blogs_v1_legacy_backup` first,
  the same way `events_v1_backup` holds the v1 events, so the record survives
  without a field nothing reads. `scripts/rollback_blog_urls.py` is removed with
  it -- it existed only to reverse the rewrite through `legacy`.
- Azure Blob Storage. Cloudinary is the only image backend.
- **`POST /auth/sign-in`.** Use `POST /auth/login` — same body, same token
  shape, including v1's `access_token` field name.
- **`POST /upload`, `GET /upload`, `DELETE /upload/{publicId}`.** Use the
  `/uploads` equivalents.

#### Removed: Deprecated

Nothing. v2.0.0 is a single cutover — the API and every consumer are released at
the same time — so no v1 path is carried behind a deprecation and nothing is
scheduled for removal in a later version. The v1 paths listed above return
`404` from the moment this ships, rather than warning first.

`tests/contract/test_v1_parity.py` records every dropped v1 route with its
successor, and `tests/test_openapi.py` fails if any operation is ever published
with `deprecated: true`.

## [v1.2.1] - 2026-03-02

### Fixed - v1.2.1

- Fix contact form CORS failure: add configurable `CORS_ORIGINS` environment variable and refactor `src/main.ts` to parse and use it with `app.enableCors`. Preserves localhost dev origins and falls back to production domains. (refs #10)
- Add `CORS_ORIGINS` to `.env.example` and document required production origin(s).
- Resolve 21 npm audit security vulnerabilities (including ReDoS and RCE risks) by adding safe `overrides` for transitive dependencies: `test-exclude`, `minimatch`, `multer`, `serialize-javascript`, and `ajv` in `package.json`. (refs #10)
- Verify test suite pass rate remains 100% after dependency adjustments.

## [v1.2.0] - 2026-03-02

### Added - v1.2.0

- Introduce full CRUD operations (POST, PUT/PATCH, DELETE) across all feature modules.
- Implement JWT-based authentication infrastructure.
- Add authorization guards and Role-Based Access Control (RBAC) to secure non-public endpoints.
- Add image upload support for all relevant POST operations.
- Implement email support endpoints.
- Add blog synchronization endpoint protected by API key authentication.
- Implement a `priority` index to documents for custom sorting.
- Add support for loading Swagger UI assets from CDN to facilitate Vercel deployments.
- Configure project for deployment on Vercel.

### Changed - v1.2.0

- Upgrade NestJS framework to the latest stable version.
- Refactor project structure: Moved DTOs and Schemas to feature modules with updated import paths.
- Improve module, controller, and service organization following NestJS best practices.
- Standardize API error handling: Implemented global `ValidationPipe` and `HttpExceptionFilter`.
- Enforce stricter input validation and consistent error response formats.
- Remove deprecated `baseUrl` option from `tsconfig.json` to prepare for TypeScript 7.0.

## [v1.1.0] - 2026-01-14

### Added - v1.1.0

- Add social media and other relevant external links to the `/about` endpoint for better representation.

### Changed - v1.1.0

- Update the `description` field in the `/about` endpoint to support an array of multiple descriptive entries, allowing for more detailed and modular content.
- Refactor the DTO (Data Transfer Object) structure to follow `camelCase` naming conventions for consistency with frontend standards.
- Update MongoDB queries to return data ordered by date for improved relevance.

## [v1.0.0] - 2026-01-13

### Added - v1.0.0

- Set up initial project structure using [NestJS](https://nestjs.com/) and [TypeScript](https://www.typescriptlang.org/) running on [Node.js](https://nodejs.org/).
- Built and tested the following RESTful API endpoints:
  - `/about` – Provides general profile information about me.
  - `/experiences` – Returns a list of my professional work experiences and roles.
  - `/educations` – Displays my academic background including degrees and institutions.
  - `/events` – Lists upcoming or past events, talks, or appearances I’ve been part of.
  - `/videos` – Links to video content such as talks, tutorials, or interviews I’ve done.
  - `/blogs` – Returns metadata or summaries of blog posts I’ve written.
  - `/communities` – Tech communities I've volunteered with, both currently and in the past.
  - `/tools` – Lists the tools, frameworks, and technologies I currently work with.
- Configured database using [MongoDB](https://www.mongodb.com/) with [Mongoose](https://mongoosejs.com/) ODM. Seeded initial data and connected it to API endpoints.
- Implemented image upload and delivery via [Azure Blob Storage](https://azure.microsoft.com/en-us/services/storage/blobs/).
- Generated interactive API documentation using [Swagger](https://swagger.io/) and [Swagger UI](https://swagger.io/tools/swagger-ui/).
- Deployed application to production using [Azure App Service](https://azure.microsoft.com/en-us/services/app-service/) with optional CI/CD.
- Integrated code linting and formatting with [ESLint](https://eslint.org/) and [Prettier](https://prettier.io/).
- Managed dependencies using [npm](https://www.npmjs.com/).

<!-- e.g., -->
<!-- Unreleased -->
<!-- v2.0.0 -->
<!-- v2.1.1 -->
<!-- v2.1.0 -->
<!-- v1.2.1 -->
<!-- v1.2.0 -->
<!-- v1.1.0 -->
<!-- v1.0.0 -->
<!-- v0.0.1 -->

[Unreleased]: https://github.com/dileepadev/api-dileepa-dev/branches
[v1.0.0]: https://github.com/dileepadev/api-dileepa-dev/releases/tag/v1.0.0
[v1.1.0]: https://github.com/dileepadev/api-dileepa-dev/releases/tag/v1.1.0
[v1.2.0]: https://github.com/dileepadev/api-dileepa-dev/releases/tag/v1.2.0
[v1.2.1]: https://github.com/dileepadev/api-dileepa-dev/releases/tag/v1.2.1
[v2.0.0]: https://github.com/dileepadev/api-dileepa-dev/releases/tag/v2.0.0
[v2.1.0]: https://github.com/dileepadev/api-dileepa-dev/releases/tag/v2.1.0
[v2.1.1]: https://github.com/dileepadev/api-dileepa-dev/releases/tag/v2.1.1
