# Supporting older Angular versions

Read this when the app is older than about Angular 15, or when the version is unknown/mixed. Detect the version first (`@angular/core` in package.json, then the lockfile for the real installed one), then use the row that matches. Old apps are the most in need of a safety net, so never skip the net because the tooling is old.

## Contents
1. API differences by version
2. Setup differences by version
3. Patterns that work on every version
4. E2E on old apps
5. Very old apps (before Angular 6)
6. Upgrade path notes

## 1. API differences by version

| Need | Old way | Newer way | Switch at |
|---|---|---|---|
| Get a provider in a test | `TestBed.get(X)` | `TestBed.inject(X)` | 9 (`get` deprecated; removed later) |
| Async test wrapper | `async(() => ...)` | `waitForAsync(() => ...)` | 10 |
| Set component input | assign `component.x = ...` then `ngOnChanges`/`detectChanges` | `fixture.componentRef.setInput('x', v)` | 14.1 |
| HTTP testing | `HttpClientTestingModule` | `provideHttpClient()` + `provideHttpClientTesting()` | 15 |
| Compiler | ViewEngine (`entryComponents` needed) | Ivy | 9 default, ViewEngine removed in 13 |
| RxJS operators import | `rxjs/operators` | also `rxjs` directly | 7.2 |
| Promise from Observable | `toPromise()` | `firstValueFrom` / `lastValueFrom` | RxJS 7 |
| Guards | class guards (`CanActivate`) | functional guards | 14.2 to 15 |
| E2E | Protractor | Playwright/Cypress | Protractor deprecated 15, removed 16 |

Write tests with the API of the version the app is on today. Do not use a newer API that does not exist yet. Where a rename is coming (`TestBed.get` to `inject`, `async` to `waitForAsync`), wrap it in one small helper file so the upgrade touches one place:

```ts
// test-utils/compat.ts
export const getProvider = <T>(token: any): T =>
  ((TestBed as any).inject ?? (TestBed as any).get).call(TestBed, token);
```

## 2. Setup differences by version
- **Runner:** Angular before about 12 almost always uses Karma + Jasmine. Keep it. Do not switch to Jest as part of building the net; that is a separate migration. If the project already uses Jest, check that `jest-preset-angular` matches the Angular version (its major tracks Angular's).
- **Node:** old Angular CLIs need old Node (for example Angular 8 to 10 era works on Node 10 to 12; newer Node can break `node-sass`, webpack 4). Check `engines` and the CI image, and use `nvm`/Volta to run the baseline on the Node version the project really uses. A baseline that only goes green on the wrong Node proves nothing.
- **Behind a corporate proxy/SSL inspection:** `npm install` for old toolchains may need `npm config set proxy/https-proxy/cafile`. Prefer reusing the existing `node_modules`/lockfile over a fresh resolve, which can pull newer, incompatible minors.
- **Browsers:** Karma `ChromeHeadless` with `--no-sandbox` in CI containers. Pin the Chrome/Puppeteer version if the old Karma launcher breaks on new Chrome.
- **Strictness:** old projects often have `strict: false`. Do not turn strict mode on while building the net.

## 3. Patterns that work on every version
These avoid APIs that differ across versions:

**Test-host component** (works without `setInput`, with any Angular since 2):
```ts
@Component({ template: `<app-cart [items]="items" (checkout)="done = $event"></app-cart>` })
class HostComponent { items: any[] = []; done: any; }

TestBed.configureTestingModule({ declarations: [CartComponent, HostComponent] });
const fixture = TestBed.createComponent(HostComponent);
fixture.componentInstance.items = [{ name: 'A', qty: 2 }];
fixture.detectChanges();
```
Because the host drives inputs and outputs through the template, the same test survives the move to standalone components and signal inputs.

**Query the DOM with `nativeElement.querySelector`**, not framework internals. `By.css` via `debugElement` also works on all versions.

**Async:** prefer `fakeAsync` + `tick`/`flush` and `fixture.whenStable()` (exist on all versions) over `done` callbacks.

**Services with no DI needs:** instantiate with `new` and fakes; this has zero version coupling.

**HTTP:** use `HttpClientTestingModule` + `HttpTestingController` on versions before 15 (same `expectOne`/`flush`/`verify` assertions as in patterns.md).

**NgModule-based apps:** tests declare the component and import only what the template needs. If a template uses many child components, use `schemas: [NO_ERRORS_SCHEMA]` sparingly and say so in a comment; it hides missing declarations, but it keeps the test about this component's behavior.

## 4. E2E on old apps
Protractor is frozen and tied to old Selenium/WebDriver. If the app already has Protractor specs, keep and run them as the baseline. For new smoke tests, Cypress or Playwright can test an old Angular app from the outside, since they only drive the browser. Install them in a separate folder (own `package.json`) so they can use a modern Node without disturbing the app's old toolchain. Keep to 2 to 5 critical flows with seeded or mocked backend data.

## 5. Very old apps (before Angular 6)
`ng update` does not exist before Angular 6, so upgrades are manual (edit dependencies, follow each release's changelog and the official update guide). That makes the net even more important:
- Raise coverage on logic first (services, pipes, validators). It is independent of the version.
- Expect `rxjs-compat` bridging when moving RxJS 5 to 6; characterize stream outputs before changing imports.
- Prefer a smaller number of bigger hops only if the update guide supports it; otherwise still go one major at a time.

## 6. Upgrade path notes
- The official guide at https://angular.dev/update-guide (and its older host) gives the steps per from-to version. Always read it for the exact hop.
- Upgrade one major at a time. Between hops, run the whole net and commit.
- If the app is stuck far behind (for example 8 to 19), plan many hops. Do not skip the middle ones. Each hop may need a different Node version, so record the Node version per hop in the upgrade checklist.
- Third-party libraries (Material, NgRx, ngx-*) have their own compatibility matrix. List them in the recon step and check each one's supported Angular range before the first hop.
