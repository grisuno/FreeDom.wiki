# src/shims

*Community 22 | 3 files | cohesion 1.00*

## Definition

This community groups 3 file(s) rooted at `src/shims` with dominant language js (cohesion 1.00). Central symbols: `#find`, `#key`, `Cache`, `CacheStorage`, `DOMQuad`, `Geolocation`, `GeolocationCoordinates`, `GeolocationPosition`. Core file: [`src/shims/platform.js`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/platform.js) (69 symbols). Documented purpose: Structured clone (HTML 2.7, spec/js_clone.md): one algorithm for structuredClone, workers, ports and windows. No recursion (a long list is only a long list), an.

## Files

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`src/shims/clone.js`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/clone.js) | js | utility | 12 | yes |
| [`src/shims/platform.js`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/platform.js) | js | utility | 69 | yes |
| [`src/shims/worker.js`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/worker.js) | js | utility | 25 | yes |

## Key Symbols

- `fail` (function, [`src/shims/clone.js:8`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/clone.js#L8))
- `of` (class, [`src/shims/clone.js:11`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/clone.js#L11))
- `plain` (function, [`src/shims/clone.js:12`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/clone.js#L12)) - Structured clone (HTML 2.7, spec/js_clone.md): one algorithm for structuredClone, workers, ports and
- `platform` (function, [`src/shims/clone.js:24`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/clone.js#L24)) - const known = new WeakMap(), ERR = ['Error', 'EvalError', 'RangeError', 'ReferenceError', 'SyntaxErr
- `kind` (function, [`src/shims/clone.js:40`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/clone.js#L40))
- `transfers` (function, [`src/shims/clone.js:49`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/clone.js#L49)) - return undefined; } /* The kind of a value, with the brand of the builtin behind its tag checked. co
- `clone` (function, [`src/shims/clone.js:63`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/clone.js#L63)) - function transfers(list, self) { const ports = [], bufs = [], seen = new Set(); if (list === undefin
- `put` (function, [`src/shims/clone.js:69`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/clone.js#L69)) - if (g.MessagePort && t instanceof g.MessagePort) ports.push(t); else if (call(OTS, t) === '[object A
- `copy` (function, [`src/shims/clone.js:70`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/clone.js#L70))
- `json` (function, [`src/shims/clone.js:114`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/clone.js#L114))
- `set` (function, [`src/shims/clone.js:160`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/clone.js#L160))
- `build` (function, [`src/shims/clone.js:163`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/clone.js#L163))
- `reject` (function, [`src/shims/platform.js:6`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/platform.js#L6))
- `DOMQuad` (class, [`src/shims/platform.js:8`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/platform.js#L8))
- `constructor` (method, [`src/shims/platform.js:9`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/platform.js#L9))
- `fromRect` (method, [`src/shims/platform.js:10`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/platform.js#L10))
- `fromQuad` (method, [`src/shims/platform.js:11`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/platform.js#L11))
- `p1` (method, [`src/shims/platform.js:12`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/platform.js#L12))
- `getBounds` (method, [`src/shims/platform.js:13`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/platform.js#L13))
- `toJSON` (method, [`src/shims/platform.js:14`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/platform.js#L14))
- `Notification` (class, [`src/shims/platform.js:20`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/platform.js#L20))
- `constructor` (method, [`src/shims/platform.js:21`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/platform.js#L21))
- `close` (method, [`src/shims/platform.js:22`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/platform.js#L22))
- `permission` (method, [`src/shims/platform.js:23`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/platform.js#L23))
- `requestPermission` (method, [`src/shims/platform.js:24`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/platform.js#L24))
- `ServiceWorkerContainer` (class, [`src/shims/platform.js:28`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/platform.js#L28))
- `constructor` (method, [`src/shims/platform.js:29`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/platform.js#L29))
- `controller` (method, [`src/shims/platform.js:30`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/platform.js#L30))
- `register` (method, [`src/shims/platform.js:31`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/platform.js#L31))
- `WakeLock` (class, [`src/shims/platform.js:34`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/platform.js#L34))

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 6
- Cross-boundary resolved imports (EXTRACTED): 0

## Connections

- No cross-community bridges recorded. This community is self-contained.

## Risks

- [cycle] [`src/shims/clone.js`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/clone.js) -> [`src/shims/platform.js`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/platform.js) -> [`src/shims/clone.js`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/clone.js)
- [cycle] [`src/shims/clone.js`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/clone.js) -> [`src/shims/platform.js`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/platform.js) -> [`src/shims/clone.js`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/clone.js)
- [cycle] [`src/shims/clone.js`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/clone.js) -> [`src/shims/platform.js`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/platform.js) -> [`src/shims/clone.js`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/clone.js)

## Open Questions

- Can the cycle [`src/shims/clone.js`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/clone.js) -> [`src/shims/platform.js`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/platform.js) be broken with an interface?
- What would break if the most connected file in src/shims changed?
- Should src/shims be split, given cohesion 1.00?

## Sources

- [`src/shims/clone.js`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/clone.js)
- [`src/shims/platform.js`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/platform.js)
- [`src/shims/worker.js`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/worker.js)
