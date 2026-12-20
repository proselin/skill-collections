# Characterization test patterns for Angular

Examples use Jasmine/Jest-compatible syntax. Adapt imports to the project's runner.

## Contents
1. Pure service / util (table-driven)
2. Pipe
3. Service with HTTP
4. RxJS stream behavior
5. Component DOM behavior
6. Route guard / interceptor
7. Normalizing DOM snapshots
8. Playwright critical-path smoke

## 1. Pure service / util (table-driven)
Discover outputs first (temporary `console.log`), then pin.

```ts
describe('PriceService.calculate', () => {
  const svc = new PriceService();
  const cases: [string, any, number][] = [
    ['no discount under threshold', { qty: 1, unit: 50 }, 50],
    ['discount over 100', { qty: 3, unit: 50 }, 135],
    ['zero qty', { qty: 0, unit: 50 }, 0],
    ['negative qty currently returns negative', { qty: -1, unit: 50 }, -50], // recorded as-is
  ];
  it.each(cases)('%s', (_n, input, expected) => {
    expect(svc.calculate(input)).toBe(expected);
  });
});
```
Keep "weird but current" behavior with a comment; do not fix it during the upgrade.

## 2. Pipe
```ts
it('formats null as dash', () => expect(new StatusPipe().transform(null)).toBe('-'));
```

## 3. Service with HTTP
Assert the request the app makes (method, URL, params, body) and how it maps the response.

```ts
TestBed.configureTestingModule({
  providers: [provideHttpClient(), provideHttpClientTesting(), OrderApi],
});
const api = TestBed.inject(OrderApi);
const http = TestBed.inject(HttpTestingController);

it('maps response and sends expected request', () => {
  let result: any;
  api.list({ status: 'OPEN' }).subscribe(r => (result = r));
  const req = http.expectOne(r => r.url === '/api/orders' && r.params.get('status') === 'OPEN');
  expect(req.request.method).toBe('GET');
  req.flush([{ id: 1, total: '10.5' }]);
  expect(result).toEqual([{ id: 1, total: 10.5 }]);
  http.verify();
});
```
On older Angular use `HttpClientTestingModule`; the assertions stay the same.

## 4. RxJS stream behavior
Use `TestScheduler` marbles for time-based streams (debounce, retry, switchMap), or `fakeAsync` + `tick`.

```ts
it('debounces search by 300ms', fakeAsync(() => {
  const out: string[] = [];
  svc.results$.subscribe(v => out.push(v));
  svc.query$.next('a'); tick(100);
  svc.query$.next('ab'); tick(300);
  expect(out).toEqual(['ab']);
}));
```

## 5. Component DOM behavior
Assert what the user sees and what the component emits, not internals.

```ts
const fixture = TestBed.createComponent(CartComponent);
fixture.componentRef.setInput('items', [{ name: 'A', qty: 2 }]);
fixture.detectChanges();
const text = (fixture.nativeElement as HTMLElement).textContent!.replace(/\s+/g, ' ').trim();
expect(text).toContain('A');
expect(fixture.nativeElement.querySelectorAll('[data-testid="row"]').length).toBe(1);
```
Add `data-testid` attributes only if there is no stable selector; this is a safe, tiny change made on the old version. For `*ngIf`/`*ngFor` templates, test each branch (empty list, one item, many items, error state) so the control-flow migration is covered.

## 6. Route guard / interceptor
Run the guard/interceptor in an injection context with fakes for auth/router, and assert the returned value (`true`, `UrlTree` path, modified headers). Cover allowed, denied, and expired-token cases.

## 7. Normalizing DOM snapshots
```ts
export function normalizeHtml(el: HTMLElement): string {
  return el.outerHTML
    .replace(/\s(_ngcontent|_nghost)-[a-z0-9-]+(="")?/g, '')
    .replace(/\sng-reflect-[\w-]+="[^"]*"/g, '')
    .replace(/\sng-version="[^"]*"/g, '')
    .replace(/<!--[\s\S]*?-->/g, '')
    .replace(/>\s+</g, '><')
    .trim();
}
```

## 8. Playwright critical-path smoke
2 to 5 flows only (login, main create/edit flow, one report/list page). Mock or seed the backend so results are deterministic. These catch wiring problems that unit tests miss, like routing, DI, and lazy loading, which upgrades most often break.
