# 🎭 Playwright + TypeScript E-Commerce Test Automation Framework

> Enterprise-grade, end-to-end test automation for an OpenCart storefront — **UI, API, and database** — built with Playwright, TypeScript, the Page Object Model, custom fixtures, and a purpose-built analytics reporter.

<p>

![Playwright](https://img.shields.io/badge/Playwright-1.65.0-2EAD33?logo=playwright&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-LTS-339933?logo=node.js&logoColor=white)
![Tests](https://img.shields.io/badge/Tests-49%20across%2015%20files-blueviolet)
![CI](https://img.shields.io/badge/CI-GitHub%20Actions%20%2B%20Jenkins-2088FF?logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?logo=docker&logoColor=white)
![Reporting](https://img.shields.io/badge/Reporting-Allure%20%7C%20HTML%20%7C%20JUnit%20%7C%20Custom-FF6B6B)

</p>

---

## Table of Contents

- [Why This Project](#why-this-project)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Test Inventory](#test-inventory)
- [Framework Capabilities](#framework-capabilities)
- [Reporting & Observability](#reporting--observability)
- [CI/CD Integration](#cicd-integration)
- [Containerized Execution](#containerized-execution)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Configuration](#environment-configuration)
- [Running Tests](#running-tests)
- [Test Tag Strategy](#test-tag-strategy)
- [Engineering Decisions & Trade-offs](#engineering-decisions--trade-offs)
- [Roadmap](#roadmap)
- [Author](#author)

---

## Why This Project

This is not a collection of scripts — it is a **maintainable test automation framework** designed the way a QA lead would build one for a real product team.

**What it demonstrates**

| Capability | Where you can see it |
|---|---|
| Full-stack testing (UI + API + DB) | `tests/web`, `tests/api`, `tests/db` |
| Page Object Model with cross-version resilience | `pages/` — works against OpenCart **2.x and 4.x** |
| Custom Playwright fixtures for dependency injection | `fixtures/pageFixtures.ts` |
| Data-driven testing from JSON / CSV / Excel | `tests/web/loginDataDriven.spec.ts`, `utils/DataReader.ts` |
| API contract testing with JSON Schema (Ajv) | `tests/api/fakestore-schemas.api.spec.ts`, `api/schemas/` |
| Synthetic test data generation | `utils/dataGenerator.ts` (Faker) |
| Database assertion & cleanup discipline | `tests/db/customer.registration.database.spec.ts` |
| Custom analytics reporter with live dashboard | `utils/CustomReporter.ts` |
| CI/CD pipelines (GitHub Actions + Jenkins) | `.github/workflows/playwright.yml`, `Jenkinsfile` |
| Containerized, reproducible execution | `Dockerfile`, `docker-compose.yml` |
| Failure diagnostics: trace, video, screenshot | `playwright.config.ts`, custom report |

**Measured scope:** 49 executable tests across 15 spec files — 12 UI tests (8 web specs, one data-driven with 5 rows), 36 API scenarios, and 1 UI→Admin→MySQL integration test.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Test runner | Playwright Test `1.65.0` |
| Language | TypeScript (`strict: true`, transpiled by Playwright) |
| Design pattern | Page Object Model + Fixtures |
| API validation | Playwright `request` + Ajv JSON Schema |
| Test data | Faker, JSON, CSV (`csv-parse`), Excel (`xlsx`) |
| Database | MySQL (`mysql2/promise`) |
| Reporting | Allure, Playwright HTML, JUnit XML, Custom HTML dashboard |
| Utilities | `dotenv` |
| Installed, reserved for roadmap | `@axe-core/playwright` (accessibility), `luxon` (date arithmetic) |
| CI/CD | GitHub Actions, Jenkins (declarative) |
| Container | Docker (`mcr.microsoft.com/playwright:v1.65.0-noble`) |

---

## Architecture

```mermaid
flowchart TB
    subgraph Config["Configuration"]
        ENV[".env / .env.example"]
        CFG["playwright.config.ts<br/>reporters · retries · artifacts · tags"]
    end

    subgraph Tests["Test Layer — tests/"]
        WEB["web/ · 8 spec files<br/>login · register · search · cart · e2e"]
        API["api/ · 6 spec files<br/>products · users · carts · auth · workflows · schemas"]
        DB["db/ · 1 spec file<br/>UI → Admin → MySQL"]
    end

    subgraph Framework["Framework Layer"]
        FIX["fixtures/pageFixtures.ts<br/>injected page objects"]
        POM["pages/ · 8 Page Objects<br/>OpenCart 2.x + 4.x compatible"]
        UTIL["utils/<br/>DataReader · Faker · dbClient · Helper"]
        ROUTES["api/endpoints/routes.ts<br/>route registry"]
        SCHEMA["api/schemas/<br/>JSON contracts"]
    end

    subgraph Report["Reporting Layer"]
        CUSTOM["CustomReporter.ts<br/>live dashboard · history"]
        ALLURE["Allure"]
        HTML["Playwright HTML"]
        JUNIT["JUnit XML"]
    end

    subgraph Targets["System Under Test"]
        STORE["OpenCart Storefront"]
        FAKE["FakeStore API"]
        MYSQL["MySQL"]
        ADMIN["OpenCart Admin"]
    end

    ENV --> CFG
    CFG --> Tests
    FIX --> Tests
    Tests --> POM
    Tests --> UTIL
    Tests --> ROUTES
    API --> SCHEMA
    POM --> STORE
    POM --> ADMIN
    ROUTES --> FAKE
    UTIL --> MYSQL
    Tests --> Report
    CUSTOM --> Report
```

**Execution flow**

1. Playwright loads `.env` and `playwright.config.ts` (default tag filter `@master`, single worker, chromium).
2. Each spec imports `test`/`expect` from `fixtures/pageFixtures.ts`.
3. The `homePage` fixture navigates to `WEB_APP_URL` and waits for storefront readiness (tolerates bot-protection challenge pages).
4. Page Objects receive the `page` instance and encapsulate all locators and user actions.
5. Assertions run against visible state, API responses, or SQL query results.
6. All five reporters emit artifacts simultaneously; the custom reporter writes a live, self-refreshing HTML dashboard.

---

## Test Inventory

**49 tests · 15 spec files**

### Web / UI — 12 tests

| Spec | Test | Tags |
|---|---|---|
| `validLogin.spec.ts` | Valid customer login | `@master @sanity @regression @web` |
| `invalidLogin.spec.ts` | Invalid credentials rejected with warning | `@master @regression @web` |
| `logout.spec.ts` | Login → logout → guest state restored | `@master @sanity @regression @web` |
| `userRegistration.spec.ts` | Register with unique Faker identity | `@master @sanity @regression @web` |
| `productSearch.spec.ts` | Search returns expected product | `@master @sanity @regression @web` |
| `addToCart.spec.ts` | Search → product → cart quantity verified | `@master @sanity @regression @web` |
| `loginDataDriven.spec.ts` | **5 rows** from `opencart_logindata.json` (valid, invalid, blank email, blank password, both blank) | `@master @regression @web @datadriven` |
| `endToEndShoppingFlow.spec.ts` | 15-step journey: register → logout → login → search → cart → price/total checks → **zero page errors** | `@master @sanity @regression @web @end-to-end` |

### API — 36 tests (FakeStore)

| Spec | Coverage |
|---|---|
| `fakestore-products.api.spec.ts` | GET all / by id / limit / sort asc+desc / categories / by category · POST · PUT · DELETE |
| `fakestore-users.api.spec.ts` | GET all / by id / limit / sort asc+desc · POST · PUT · DELETE |
| `fakestore-carts.api.spec.ts` | GET all / by id / date-range / by user / limit / sort asc+desc · POST · PUT · DELETE |
| `fakestore-auth.api.spec.ts` | Valid login returns token (201) · invalid login returns 401 + exact error message |
| `fakestore-workflows.api.spec.ts` | Full **POST → PUT → DELETE** CRUD chains for products, users, and carts |
| `fakestore-schemas.api.spec.ts` | Ajv contract validation for product, user, and cart responses |

Every create test **cleans up after itself** (deletes the created resource), keeping the suite idempotent and re-runnable.

### Database — 1 test

`customer.registration.database.spec.ts` — a true three-tier verification:

1. Register a unique customer through the storefront UI.
2. Assert the record appears in the **OpenCart Admin** customer list, enabled.
3. Assert the row in **MySQL** (`oc_customer`) matches first name, last name, email, and `status = 1`.
4. `finally` block deletes the test customer — no data pollution.

The schema is probed at runtime (`SHOW COLUMNS`) so the test adapts if `date_added` is absent.

---

## Framework Capabilities

### 1. Page Object Model — cross-version resilience
All 8 page objects are written to survive **OpenCart 2.x and 4.x**. Where the DOM differs, locators accept both:

```ts
// 4.x renders "Total", 2.x renders "Total:" — accept both.
this.totalRow = page.getByRole("row").filter({ has: page.getByText(/^Total:?$/) });
```

```ts
// Navigate by target route — 2.x adds icon glyphs that break accessible-name matching.
this.loginLink = page.locator('#top a[href*="route=account/login"]').first();
```

This is deliberate: a framework that only works on one build is a framework that breaks on upgrade.

### 2. Custom fixtures — dependency injection, zero boilerplate
Tests declare what they need; the fixture builds it.

```ts
test("Add product to cart @master @sanity @regression @web", async ({
  homePage, searchResultsPage, productPage, cartPage,
}) => { /* ... */ });
```

`homePage` is not just an object — it navigates to the app and waits for the storefront to be interactive, including a 45s tolerance for Cloudflare-style challenge pages.

### 3. Data-driven testing — three formats supported
`utils/DataReader.ts` exposes `readJson`, `readCsv`, and `readExcel`, so the same test logic can be driven from any external file. The login suite reads JSON and generates **one independent test per row** — a failure isolates to its row.

Environment-aware placeholders keep the data portable:

```json
{ "email": "${APP_EMAIL}", "password": "${APP_PASSWORD}", "expected": "success" }
```

### 4. API contract testing with JSON Schema
`api/schemas/*.json` define the expected shape of product, user, and cart payloads. Ajv validates live responses, catching silent contract drift that status-code checks miss.

```ts
const validate = new Ajv().compile(readSchema('product_api_schema.json'));
expect(validate(product), JSON.stringify(validate.errors)).toBe(true);
```

### 5. Synthetic data generation
`RandomDataUtil` wraps Faker and produces unique emails (`local.timestamp@domain`) so parallel or repeated runs never collide on the same registration.

### 6. Defensive assertion design
Assertions carry a **message** so failures are self-documenting in reports:

```ts
expect(users.length, 'Users response should not be empty').toBeGreaterThan(0);
```

### 7. Artifact capture on failure
Configured centrally: trace on first retry, screenshot on failure, video retained on failure. Nothing to remember per test.

---

## Reporting & Observability

Five reporters run in parallel on every execution:

| Reporter | Output | Purpose |
|---|---|---|
| `list` | Console | Real-time per-step feedback |
| `html` | `reports/` | Playwright's native report |
| `junit` | `reports/results.xml` | CI test-result ingestion |
| `allure-playwright` | `allure-results/` | Trend + historical reporting |
| **`CustomReporter.ts`** | `custom-report/` | Purpose-built analytics dashboard |

### The custom reporter

A ~2,250-line TypeScript reporter that produces an **auto-refreshing live dashboard** during the run.

- **Live mode** — rewrites the HTML every step with `<meta http-equiv="refresh" content="5">`, so the report updates while tests execute.
- **Charts (Chart.js)** — status doughnut with pass-rate in the center, severity bar chart derived from `@blocker` / `@critical` tags, duration histogram, and duration-trend line in execution order.
- **Run history** — timestamped report per run (`report_YYYYMMDD_HHMMSS.html`), an `index.html` that always redirects to the latest, and a `history.html` index.
- **Per-test drill-down** — collapsible sections for errors and stack traces, individual test steps with duration, **per-step console logs**, **screenshots**, **video timestamps**, and downloadable **trace** files.
- **Filtering** — filter by priority (P0/P1/Smoke) and status without re-running.
- **Failure-first UX** — failed tests auto-expand on load; failed rows are tinted red.
- **Resilience** — Chart.js instances are destroyed and recreated on refresh so memory and duplicate canvases never accumulate.

> This reporter is the piece most frameworks skip. It turns test output into something a manager, a developer, and a QA engineer can all read without asking anyone for context.

---

## CI/CD Integration

### GitHub Actions — `.github/workflows/playwright.yml`

- Triggers on **push** and **pull request** to `master`, plus **manual dispatch**.
- Manual runs take three inputs: **test suite**, **browser**, and **mode** (headless/headed).
- Installs dependencies with `npm ci`, installs browsers with `--with-deps`, materializes `.env` from `.env.example`.
- Runs on `windows-latest`, 60-minute timeout.
- Uploads **Playwright HTML**, **Custom**, and **Allure** artifacts with 30-day retention, always — even on failure.

### Jenkins — `Jenkinsfile`

Declarative pipeline for Windows agents with **parameterized builds**:

| Parameter | Options |
|---|---|
| `TEST_SUITE` | `test:e2e`, `test:master`, `test:sanity`, `test:regression`, `test:api`, `test:web`, `test:datadriven` |
| `BROWSER` | `chromium`, `firefox`, `webkit` |
| `MODE` | `headless`, `headed` |

Post-build: JUnit publishing, Allure report, two `publishHTML` report links, artifact archiving, and an **HTML email notification** containing build status and direct report links.

Database tests are excluded in CI (`--grep-invert '@db'`) since they require a reachable MySQL instance.

---

## Containerized Execution

Reproducible runs on any machine with Docker — no local browser or system-dependency installation.

```bash
# Build once
docker compose build

# Run a suite
docker compose run --rm playwright-tests sanity
docker compose run --rm playwright-tests api
docker compose run --rm playwright-tests all
```

`docker-entrypoint.sh` maps a friendly suite name to the correct `npm run` script and passes any extra Playwright arguments through. Reports and artifacts are bind-mounted back to the host, and `node_modules` is preserved inside the container so the mount never shadows it.

---

## Project Structure

```
PLAYWRIGHT_OPENCART_AI/
├── api/
│   ├── endpoints/routes.ts          # Central route registry (products/users/carts/auth)
│   └── schemas/                     # JSON Schema contracts for Ajv validation
├── fixtures/
│   └── pageFixtures.ts              # Injected page objects + storefront bootstrap
├── pages/                           # Page Object Model (8 classes)
│   ├── HomePage.ts                  # search, account menu, cart navigation
│   ├── LoginPage.ts                 # login + warning assertions
│   ├── RegisterPage.ts              # registration flow
│   ├── AccountPage.ts               # My Account + logout
│   ├── AdminPage.ts                 # admin login + customer search
│   ├── ProductPage.ts               # product details + add to cart
│   ├── CartPage.ts                  # row/quantity/price/total reads
│   └── SearchResultsPage.ts         # result presence + open product
├── tests/
│   ├── web/                         # 8 UI specs
│   ├── api/                         # 6 API specs + shared support module
│   └── db/                          # 1 UI→Admin→MySQL spec
├── testdata/                        # opencart_logindata.{json,csv,xlsx}
├── utils/
│   ├── CustomReporter.ts            # live analytics dashboard reporter
│   ├── DataReader.ts                # JSON / CSV / Excel providers
│   ├── dataGenerator.ts             # Faker-based synthetic data
│   ├── dbClient.ts                  # MySQL connection + query helper
│   └── helper.ts                    # price parsing, env-aware credentials
├── playwright.config.ts             # reporters, artifacts, projects, tag filter
├── Dockerfile / docker-compose.yml  # Containerized execution
├── Jenkinsfile                      # Parameterized CI pipeline
└── .github/workflows/playwright.yml # GitHub Actions pipeline
```

---

## Getting Started

### Prerequisites

- **Node.js** 18+ (LTS)
- **npm** 9+
- **MySQL** (only for `@db` tests)
- **Docker** (optional, for containerized runs)
- Network access to the storefront and FakeStore API

### Installation

```bash
# 1. Clone
git clone https://github.com/sagar-bankar/PLAYWRIGHT_OPENCART_AI_V1.git
cd PLAYWRIGHT_OPENCART_AI_V1

# 2. Install dependencies
npm ci

# 3. Install Playwright browsers
npx playwright install --with-deps

# 4. Create your environment file
cp .env.example .env        # Windows: Copy-Item .env.example .env

# 5. Edit .env with your storefront URL, credentials, and DB details
```

### Verify the setup

```bash
npx playwright test --list
# Total: 49 tests in 15 files
```

---

## Environment Configuration

All configuration is externalized in `.env`. Nothing is hardcoded in test logic.

| Variable | Purpose | Example |
|---|---|---|
| `APP_ENV` | Target environment label | `qa` |
| `WEB_APP_URL` | Storefront under test | `https://tutorialsninja.com/demo/` |
| `APP_EMAIL` / `APP_PASSWORD` | Local customer credentials | `qa.user@example.com` |
| `REMOTE_APP_EMAIL` / `REMOTE_APP_PASSWORD` | Public demo credentials | `pavanol@xyz.com` |
| `ADMIN_USERNAME` / `ADMIN_PASSWORD` | OpenCart admin login (`@db`) | `admin` / `admin` |
| `API_BASE_URL` | FakeStore API base | `https://fakestoreapi.com` |
| `DB_HOST` / `DB_PORT` / `DB_USER` / `DB_PASSWORD` / `DB_NAME` | MySQL connection (`@db`) | `localhost` / `3306` / `root` / — / `openshop` |
| `CI` | Enables headless mode + 2 retries | `1` |

`utils/helper.ts` selects credentials by host: local installs use `APP_*`, public demos use `REMOTE_APP_*`. The same suite therefore runs unchanged across environments.

**Security:** `.env` is gitignored. Only `.env.example` is committed, with placeholder values.

---

## Running Tests

### By tag (recommended)

```bash
npm run test:master       # Core suite (default tag filter in config)
npm run test:sanity       # Fast smoke checks
npm run test:regression   # Full regression
npm run test:web          # UI only
npm run test:api          # API only
npm run test:e2e          # End-to-end journeys
npm run test:datadriven   # Data-driven suites
```

### Targeted runs

```bash
# Single file
npx playwright test tests/web/addToCart.spec.ts

# Single test by title
npx playwright test -g "Valid login"

# Specific browser
npx playwright test --project=chromium

# Headed / debug
npx playwright test --grep @sanity --headed
npx playwright test --grep @sanity --debug

# UI mode (time-travel debugging)
npx playwright test --ui

# Exclude database tests (e.g. in CI without MySQL)
npx playwright test --grep-invert @db

# View the last HTML report
npx playwright show-report reports
```

### Viewing results

| Report | Command / Location |
|---|---|
| Playwright HTML | `npx playwright show-report reports` |
| Custom dashboard | open `custom-report/index.html` |
| Allure | `npx allure serve allure-results` |
| JUnit XML | `reports/results.xml` |
| Traces | `npx playwright show-trace <file>.zip` |

---

## Test Tag Strategy

Tags drive selective execution in both local runs and CI. Each test declares its suite membership in its title.

| Tag | Meaning | Typical trigger |
|---|---|---|
| `@master` | Core suite — always must pass | Every `npx playwright test` (config default) |
| `@sanity` | Fast critical-path smoke | Pre-merge / post-deploy |
| `@regression` | Full functional coverage | Nightly / release candidate |
| `@web` | UI tests only | UI pipeline |
| `@api` | API tests only | API pipeline |
| `@e2e` | Multi-step business journeys | Release validation |
| `@datadriven` | External-file-driven tests | Data validation |
| `@db` | Requires MySQL | Local / dedicated DB environment |
| `@blocker` / `@critical` | Severity, consumed by the custom reporter's severity chart | Release gating |

Tags are additive — a single test can belong to several suites:

```ts
test("Add product to cart test @master @sanity @regression @web", async (...) => { ... });
```

---

## Engineering Decisions & Trade-offs

| Decision | Rationale |
|---|---|
| **Single worker by default** | The public demo storefront is shared and stateful; serial execution avoids cross-test interference. Parallelism is a one-line config change once a dedicated environment exists. |
| **`grep: /@master/` in config** | `npx playwright test` intentionally runs the *core* suite, not everything. Prevents accidental long runs. |
| **Fixtures over `beforeEach`** | Explicit dependencies per test, no shared mutable state, and the storefront bootstrap happens once per test rather than being duplicated. |
| **Cross-version locators** | The framework targets both OpenCart 2.x and 4.x, so tests survive platform upgrades instead of being rewritten. |
| **API create-then-delete** | Keeps the public FakeStore API pollution-free and the suite re-runnable. |
| **DB cleanup in `finally`** | Guarantees test data is removed even when an assertion throws. |
| **Runtime schema probing** | The DB test checks `SHOW COLUMNS` before asserting, so it degrades gracefully across OpenCart schema versions. |
| **Custom reporter over stock HTML** | Stock reports answer "what failed". The custom dashboard answers "how healthy is this run, which suite, how slow, how severe" — for a wider audience. |
| **Failure artifacts, not always-on** | Trace/video capture is expensive; capturing on first retry and on failure balances diagnostics against runtime. |

---

## Roadmap

- [ ] Visual regression snapshots for key storefront pages
- [ ] Accessibility (axe-core) assertions promoted to a dedicated `@a11y` suite
- [ ] API response-time budget assertions (performance guardrails)
- [ ] Multi-browser matrix enabled in CI (Firefox + WebKit projects are already scaffolded)
- [ ] Sharding across CI runners once a dedicated, isolated environment is available
- [ ] Slack/Teams notification hook alongside email

---

## Author

**Sagar Bankar** — Software Engineer / SDET

Built as a demonstration of production-grade test automation: architecture, maintainability, observability, and CI/CD — not just test scripts.

- GitHub: [@sagar-bankar](https://github.com/sagar-bankar)

---

<p align="center"><em>If this framework is useful to you, consider giving the repository a ⭐.</em></p>
