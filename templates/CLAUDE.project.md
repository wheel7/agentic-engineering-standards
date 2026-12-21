# CLAUDE.md - <PROJECT NAME>

<!--
Copy this file to the root of your project as CLAUDE.md.

Every project under these standards is full stack: a .NET API and a React frontend in one
repository. That is why there is one template and not one per stack.

Precondition: the standards are added as a submodule in .standards
    git submodule add https://github.com/wheel7/agentic-engineering-standards.git .standards

The skills come from the same repository, installed once as a plugin rather than
per project:
    claude plugin marketplace add wheel7/agentic-engineering-standards
    claude plugin install wheel7@agentic-standards

Keep this file THIN. Anything that applies to other projects too does not belong here,
but in the agentic-engineering-standards repo. Replace all <placeholders> below.
-->

## Standards

These apply to this project. They live in the submodule `.standards`; changes to them
go through a PR in that repo, not here.

@.standards/general/language.md
@.standards/general/testing.md
@.standards/general/git-workflow.md
@.standards/general/security.md
@.standards/general/api-contracts.md
@.standards/dotnet/ARCHITECTURE.md
<!-- Domain-driven design is the default. Remove the line below only when the project chose ARCHITECTURE.md alone at setup. -->
@.standards/dotnet/DDD.md
@.standards/dotnet/solution-layout.md
@.standards/dotnet/testing.md
@.standards/react/ARCHITECTURE.md
@.standards/react/testing.md
@.standards/ops/database.md
@.standards/ops/containers.md
@.standards/ops/environments.md
@.standards/ops/ci-cd.md

> Note: the React standards are a **draft** at the moment. If this project deviates from
> them, note that below - that is valuable input for the review.

Updating to the latest version:

```bash
git submodule update --remote .standards
```

Do that in a PR of its own, so the change in the standards is visible in the diff.

---

## Specific to this repo

### Solution

<!-- The product name determines the project names: <Product>.Domain, <Product>.Api, etc.
     The React frontend is an entry point like any other and lives in src/<Product>.Web.
     See .standards/dotnet/solution-layout.md. -->

- **Product name**: <Product>
- **Entry points**: <Product>.Api, <Product>.Web <and optionally .Worker>
- **Architecture**: <domain-driven design, dotnet/DDD.md (the default) / dotnet/ARCHITECTURE.md alone, because ...>
- **Tenants**: <none / multi-tenant; the tenant is called ... (`<Tenant>Id`), and how a request knows its tenant>
- **Roles per tenant**: <which roles hold per tenant and which above all tenants; whether one person can hold roles in several tenants, and whether they then choose one or see them together; whether people sign in by invitation only>

### Language

<!-- Technical vocabulary is always English. Domain concepts are either in the language
     of the users or in English, chosen once at the start. See
     .standards/general/language.md. Decide this once, here, because a team that never
     decides ends up with both. The same word is used in classes, endpoints, routes and
     tables; route actions (new, edit) are always English. -->

- **Language of the users**: <Dutch / English / ...>
- **Domain concepts in code**: <the language of the users / English>
- **Agreed domain terms**: <Polis, Schademelding, ... - the words that must not be translated>
- **Glossary** (only when domain concepts are English and the users speak another language):
  <users' word -> code word, e.g. lid -> Member, ligplaats -> Location>
- **Documentation in this repo**: <English / Dutch>
- **Commit messages and pull request titles**: English
- **Pull request descriptions, comments and issues**: <English / Dutch>

### Domain

<!-- What is this application about? Which key concepts do you need to know?
     For example: entities, how they relate to each other, and the most important
     business rules that cannot be read from the code. -->

- **Key concepts**: <...>
- **Most important business rules**: <...>
- **Most important screens / flows**: <...>
- **External systems we integrate with**: <...>

### People and approval

<!-- Who decides what. One person can hold both roles. The flow and the gates are in
     .standards/general/from-idea-to-code.md. -->

- **Product owner**: <name, GitHub login, developer or not>
- **Developer**: <name, GitHub login>
- **Features are built from an approved issue**: refine with `/wheel7:refine`, design the
  screen with `/wheel7:prototype` and build with `/wheel7:implement` once the developer gave
  the issue the label `ready`.

### Authentication

<!-- Authentication runs through an external provider. The identity model, the users and
     user_identities tables and the audit columns are described in
     .standards/ops/database.md. Only record what is specific to this project here. -->

- **Provider**: <Kinde / Entra ID>
- **Tenant or environment**: <...>
- **Audience per environment**: <product>-local, <product>-test, <product>-production, each an
  API at the provider with this application switched on. See .standards/ops/environments.md
  chapter 4.
- **System user id**: <the seeded UUID used for writes with no logged-in user>
- **From the tokens**: the access token gives the API the subject and the email address only
  (in Kinde: "Customize access token", Email on). The name comes from the ID token, sent by
  the frontend to `POST /me/sync`, and fills an empty name only.
- **Roles**: <the roles, in our own database, and what each may do. Never at the provider;
  see .standards/general/security.md chapter 2>
- **First admin**: <the subjects in Authorization:AdminSubjects per environment, or where
  they are set; see .standards/ops/database.md chapter 4>
- **How the frontend logs in**: <which flow, and where the token comes from>
- **Registered for development**: <https://localhost:xxxx> as callback URL and as logout URL

### Database

<!-- Which database, where does it run, how do you get to it? -->

- **Type**: PostgreSQL <major version, same in the AppHost, docker-compose.yml and production>
- **Local connection string**: set by the AppHost under Aspire, and in `docker-compose.yml`
  for the compose stack; if this project deviates from that, note here how.
- **Looking in the database**: pgAdmin, through its link in the Aspire dashboard.
- **Migrations**: `aspire run` applies them through `.DbMigrator`. Adding one, and applying it
  to the compose database:

```bash
dotnet ef migrations add <Name> --project src/<Product>.Infrastructure --startup-project src/<Product>.Api
dotnet ef database update       --project src/<Product>.Infrastructure --startup-project src/<Product>.Api
```

- **Test data / seeding**: <...>

### Frontend technology choices

<!-- The React standard deliberately leaves these choices open. Fill in what THIS project does. -->

- **Framework / bundler**: <Vite / Next.js / ...>
- **Routing**: <...>
- **Server state / data access**: <TanStack Query / fetch in hooks / ...>
- **Client state**: <...>
- **Styling**: <Tailwind / CSS Modules / ...>
- **Forms and validation**: <...>
- **Component library**: <...>
- **Is the API client generated from OpenAPI?**: <yes/no, and with which command>

### Running locally

```bash
# Once per machine:
dotnet tool install --global aspire.cli

# Everything: database with pgAdmin, migrations, API and frontend, with the dashboard.
aspire run

# The compose stack, for the journeys. It takes the API port too, so not next to Aspire.
docker compose up -d --wait
```

<!-- Two fixed ports, chosen during setup and not the defaults of the tools, both on HTTPS.
     The identity provider only redirects to a registered callback URL, scheme and port
     included, so the frontend has to stay where it was registered.
     See .standards/ops/containers.md chapter 3. -->

- **Port block** (from .standards/ops/ports.md): <50x0>
- **Aspire dashboard**: <https://localhost:xxxx - 1>
- **Local frontend URL**: <https://localhost:xxxx>, fixed and strict
- **Local API URL**: <https://localhost:yyyy>, under Aspire and `dotnet run`, and as the
  host side of the port mapping in compose. The frontend reaches it at `/api` on its own
  URL, through the dev server's proxy.
- **Local HTTPS certificate**: the ASP.NET development certificate, once per machine, from
  the repository root. `.certs/` holds a private key and is not in git.

```bash
dotnet dev-certs https --trust
dotnet dev-certs https -ep .certs/localhost.pem --format Pem -np
# Linux and macOS only:
chmod 644 .certs/localhost.pem .certs/localhost.key
```

- **Required secrets**: <which ones, and how do you set them up - e.g. dotnet user-secrets>
- **Required frontend environment variables**: <which ones, and where do you set them - e.g. .env.local>
- **Dependencies that must be running**: <database, message broker, mock services>
- **Running backend tests**: `dotnet test`
- **Running frontend tests**: `npm test` in `src/<Product>.Web`
- **Lint and typecheck**: `npm run lint` / `npx tsc -b` in `src/<Product>.Web`
- **Running the journeys**: `npx playwright test` in `tests/<Product>.E2ETests`

### Hosting and environments

<!-- Where does this run, how does it get there, and how do you get it back when it goes
     wrong? The generic conventions are in .standards/ops/environments.md; here only what
     differs per project. Drop the rows for environments this project does not have. -->

- **API runs on**: <own Debian host with Docker / ... >
- **Frontend is served from**: <static hosting / CDN / ... >
- **Deploy**: <which workflow, and what triggers it>
- **Rolling back**: <how, and who is allowed to>
- **Logs and alerting**: <where do you look when it goes wrong>

| Environment | URLs | Database | App registration | Deploy approved by |
|---|---|---|---|---|
| Test | <test.example.com, API under /api> | rebuilt on deploy | <name> | automatic |
| Acceptance | <acc.example.com, API under /api> | persists | <name> | <who> |
| Production | <example.com, API under /api> | persists | <name> | <who> |

- **Seed data for test**: <where it lives, and what is in it>
- **Acceptance refresh**: <how often, and where the anonymization runs>
- **Secrets**: <which GitHub Environment holds what>
- **Outgoing IP address** (for allowlists at partners): <acceptance, production; never test>

### Deviations from the standard

<!-- Does this project deliberately deviate from .standards? Note that here WITH the reason.
     Without a reason it gets accidentally "fixed" later on. If nothing is listed here,
     the standard applies in full. -->

- <No known deviations.>

### Other

<!-- Pitfalls, oddities that grew over time, things everyone trips over. -->

- <...>
