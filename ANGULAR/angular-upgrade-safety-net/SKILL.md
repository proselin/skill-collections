---
name: angular-upgrade-safety-net
description: Build a characterization-test safety net (tests that capture what the code does today) BEFORE upgrading an Angular app to a newer major version, then use it to verify each upgrade step. Use whenever the user mentions upgrading Angular, ng update, migrating Angular 14/15/16/17/18/19+, upgrading old legacy Angular apps (Angular 2 to 14, ViewEngine, NgModules, Karma/Protractor), moving to standalone components, control flow (@if/@for), signals or inject() migrations, switching Karma to Jest, or says an Angular app has little or no tests and they are afraid of breaking it. Also use when they ask how to "capture logic", "lock behavior", "golden master" or "snapshot" Angular components, services, pipes, guards or interceptors before refactoring, even if they never say "characterization test".
---

# Angular upgrade safety net

Goal: before touching the Angular version, pin down what the app does now with tests, so each `ng update` step can be judged by facts ("still green") instead of by feel.

The core idea is a **characterization test**: run the existing code, observe the real output, and assert that output. You are not judging whether current behavior is correct, only recording it. Bugs get recorded too; fixing them is a separate job after the upgrade, otherwise you can't tell an upgrade regression from a deliberate change.

## Workflow

### 1. Recon (read-only)
- Read `package.json`, `angular.json`, `tsconfig*.json` and the lockfile: the **real installed** Angular/RxJS/TypeScript versions, the Node version the project actually builds on, test runner (Karma/Jasmine, Jest, Vitest), whether e2e exists (Protractor/Playwright/Cypress).
- **Version gate:** the app may be old (even Angular 6 to 14). If it is older than about Angular 15, or the version is unclear, read `references/legacy-versions.md` now. Write tests only with APIs that exist in the app's *current* version, because a test that uses a newer API cannot run on the baseline.
- Ask the user for the target version if not given. Check the official update guide (https://angular.dev/update-guide) for the path, since Angular must be upgraded **one major at a time**.
- Run the existing test suite and the production build first. Record the result. If the baseline is already red, tell the user and agree on what to do before continuing, because a red baseline makes every later signal ambiguous.

### 2. Rank what to protect
You will not cover everything. Rank by (business risk) x (likelihood the upgrade touches it):
1. Pure logic: services with calculations/validation, pipes, utils, NgRx/signal store reducers and selectors, form validators.
2. Boundary code that upgrades often change: HTTP interceptors, route guards/resolvers, `HttpClient` usage, router config, forms (reactive/template-driven), `async`/RxJS pipelines.
3. Components with real logic or conditional templates (these are what control-flow and standalone migrations rewrite).
4. A few end-to-end critical paths (login, the main business flow) with Playwright or Cypress, as a coarse net under the unit tests.

Show the user the ranked list and the plan before writing lots of tests.

### 3. Write characterization tests
Follow `references/patterns.md` for concrete templates (written for recent Angular; `references/legacy-versions.md` has the old-version equivalents). The rules that matter most:
- **Pick the API for the app's version.** `TestBed.get` vs `inject`, `async` vs `waitForAsync`, `HttpClientTestingModule` vs `provideHttpClientTesting`, `setInput` vs a test-host component. Isolate version-specific calls in one small helper so the upgrade changes one file, not hundreds.
- **Test behavior at the public edge**, not implementation. Assert inputs to outputs, emitted events, rendered text, HTTP requests made. Never assert private fields, internal method calls, or `ng-reflect-*` attributes. Reason: the upgrade (standalone, `inject()`, control flow, signals) rewrites internals; tests coupled to internals fail for the wrong reasons and teach the team to ignore red.
- **Discover, then pin.** Call the code with representative and edge inputs (empty, null, boundaries, error paths), print the actual result, then write it as the expected value. Use a table-driven style (`it.each` / loop over cases) so adding a case is one line.
- **Make it deterministic.** Freeze time (`jasmine.clock`, `jest.useFakeTimers`, `fakeAsync` + `tick`), seed or stub randomness, stub `Date.now`, replace HTTP with `HttpTestingController`, replace external services with fakes. A flaky characterization test is worse than none.
- **Snapshot carefully.** DOM snapshots are fine for templates, but normalize them first: strip `_ngcontent-*`, `_nghost-*`, `ng-version`, `ng-reflect-*`, and Angular comment nodes, since these differ across versions and would create noise. Prefer asserting visible text and key attributes over whole-HTML snapshots.
- **One behavior per test, named by behavior** ("applies 10% discount over 100"), not by method.

### 4. Prove the net holds
Before upgrading, make sure the tests actually detect change: temporarily break a line of logic (mutation by hand, or Stryker if the project already has it) and confirm a test fails. Then revert. Report coverage on the ranked areas, not the global number.

Commit the tests on their own, on the old Angular version, with the green result recorded. This is the baseline every later step is compared to.

### 5. Upgrade in small steps, verify each
For each major version hop:
1. `ng update @angular/core@<n> @angular/cli@<n>` (plus Material/CDK, NgRx, etc. as the update guide says), on a clean git state.
2. Build, then run unit tests, then e2e smoke.
3. Commit the step. One hop, one commit, so a regression can be bisected.

Optional migrations (standalone, control flow, `inject()`, signal inputs) are separate commits after the version hops, never mixed in. They are exactly where characterization tests pay off.

### 6. Triage failures honestly
When a test goes red after a step, classify it before touching anything:
- **Real regression** → fix the app code.
- **Test coupled to something Angular changed** (testing API, async handling, DOM noise) → fix the test setup but keep the assertion's intent, and say so in the commit message.
- **Previously hidden flakiness** → make it deterministic.

Never edit an expected value just to turn a test green without stating which category it is. Report a short table to the user: test, category, action.

## Common version-related pitfalls
- Old toolchain: run the baseline on the Node version the project really uses. A baseline that is green only on the wrong Node proves nothing, and each hop may need its own Node version.
- Test runner: Karma is deprecated in newer Angular; moving to Jest/Vitest is its own migration. Do it as a separate step, on a green baseline, not in the middle of a version hop.
- HTTP testing: older `HttpClientTestingModule` setups are being replaced by `provideHttpClient()` + `provideHttpClientTesting()`. Keep request/response assertions identical when switching.
- Zone/async: tests using `async`/`waitForAsync`/`fakeAsync` may behave differently if the app moves toward zoneless. Prefer `await fixture.whenStable()` and explicit `detectChanges()`.
- TypeScript/RxJS bumps can surface type errors in tests; fix types, not assertions.
- Always check the Node.js version required by the target Angular version before starting.

## Deliverables to give the user
1. The ranked protection plan (short).
2. The test files, grouped next to the code they cover.
3. A baseline report: versions, test counts, coverage of ranked areas, any known-red tests.
4. A step-by-step upgrade checklist with the commands for their specific version path, including the Node version and third-party library compatibility for each hop.
