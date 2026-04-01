# Browser Field `false` Repro — rolldown/rolldown#8962

Testing whether `package.json` `"browser": { "./file.js": false }` subpath mappings are honored.

## Setup

```bash
npm install
```

## Test: Rolldown standalone

```bash
npx rolldown main.js -d dist --platform browser
```

### Result: ✅ WORKS

`dist/main.js` line 30-31:
```js
//#region (ignored) node_modules/object-inspect/util.inspect.js
var require_util_inspect = /* @__PURE__ */ __commonJSMin((() => {}));
```

The `./util.inspect.js` file is correctly replaced with an empty module `(() => {})`.
No `require('util')` leaks into the bundle.

## Test: Vite 8

```bash
npx vite build
```

### Result: ✅ WORKS

The production bundle does not contain any reference to `util.inspect` or `require('util')`.

## Conclusion

**Cannot reproduce issue #8962** with:
- rolldown `1.0.0-rc.11`
- Vite `8.0.3`
- object-inspect `1.13.4` (via `qs@6.15.0`)
- Node.js v24.14.1

The browser field `false` mapping is correctly handled at multiple levels:
1. **oxc_resolver** — `resolve_browser_field()` returns `ResolveError::Ignored`
2. **rolldown** — catches `Ignored`, sets `resolved_id.ignored = true`, returns empty module
3. **Vite resolve plugin** — catches `Ignored`, returns `__vite-browser-external`, loads as `module.exports = {}`
