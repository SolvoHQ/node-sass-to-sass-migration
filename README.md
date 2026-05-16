# node-sass → Dart Sass (sass): the complete migration guide

[![freshdeps: node-sass](https://freshdeps.vercel.app/badge/npm/node-sass.svg)](https://freshdeps.vercel.app/npm/node-sass?ref=badge)

![](https://freshdeps.goatcounter.com/count?p=/gh-nodesass-readme&t=node-sass-guide-readme)

**TL;DR — the 90% fix.** node-sass is dead; `sass` (Dart Sass) is its drop-in replacement. In most projects you delete one package, install another, and the build keeps working.

```bash
npm rm node-sass node-sass-chokidar
npm i -D sass
```

If your build still breaks after that, find your exact error string below.

---

## 1. Why node-sass is dead (30-second context)

- node-sass reached **End-of-Life in July 2024**. No further releases, no security fixes.
- The GitHub repo `sass/node-sass` is **archived** (read-only).
- node-sass is a binding to **LibSass**. Both LibSass and node-sass were **formally deprecated by the Sass team in October 2020**.
- The **last Sass language feature added to LibSass was in November 2018**. Everything the language gained since (the module system, `math.div`, modern color functions, `@use`/`@forward`) does not exist in node-sass.
- node-sass **does not support Node.js > 20**. Each new Node major requires a new native binary that will never be built.
- No `calc()` evaluation, no modern CSS support, no first-class source maps for current tooling.
- **Dart Sass** — published as the `sass` package on npm — is the **one actively-maintained official implementation**. It is the reference implementation the Sass language is defined against. **~26.5M weekly npm downloads as of late April 2026.**

node-sass still pulls millions of weekly installs, purely from un-migrated legacy projects. You are not alone, and nothing about node-sass is coming back. This guide is current for 2026.

---

## 2. Find your error string

Match the **exact** text your build prints (the literal string developers paste into a search engine) to the section that fixes it.

| Verbatim error string | Cause | Fix |
|---|---|---|
| `Error: Cannot find module './build/Release/node-sass.node'` | node-sass native binary missing for this Node version / platform | [§3 The universal fix](#3-the-universal-fix) |
| `Module build failed (from ./node_modules/sass-loader/lib/loader.js): Error: Cannot find module 'node-sass'` | sass-loader is configured for node-sass, which is gone | [§4 webpack + sass-loader](#webpack--sass-loader) |
| `Node Sass version 9.0.0 is incompatible with ^4.0.0 \|\| ^5.0.0 \|\| ^6.0.0` | sass-loader ↔ node-sass version matrix mismatch | [§4 webpack + sass-loader](#webpack--sass-loader) |
| `Node Sass does not yet support your current environment: <OS> 64-bit with Unsupported runtime (NN)` | Your Node major has no prebuilt node-sass binary and never will | [§3 The universal fix](#3-the-universal-fix) |
| `gyp ERR! build error` / `node-gyp rebuild failed` | node-sass fell back to compiling native code from source and failed | [§3 The universal fix](#3-the-universal-fix) |
| `Error: Missing binding .../node_modules/node-sass/vendor/...` | node-sass binary for the current platform/Node ABI is absent | [§3 The universal fix](#3-the-universal-fix) |
| `The legacy JS API is deprecated and will be removed in Dart Sass 2.0.0.` | You migrated to `sass` but something still calls the old `render()`/`renderSync()` API | [§6 Legacy JS API → modern API](#6-legacy-js-api--modern-api) |
| `Using / for division outside of calc() is deprecated and will be removed in Dart Sass 2.0.0.` | Dart Sass no longer treats `/` as division | [§5 Strict-syntax breakage](#5-strict-syntax-breakage-dart-sass-is-stricter-than-libsass) |
| `expected selector.` / `/deep/ is not a valid selector` | `/deep/` / `>>>` deep selectors — invalid in Dart Sass | [§5 Strict-syntax breakage](#5-strict-syntax-breakage-dart-sass-is-stricter-than-libsass) |
| `Sass @import rules are deprecated and will be removed in Dart Sass 3.0.0.` | `@import` is being phased out for the module system | [§5 Strict-syntax breakage](#5-strict-syntax-breakage-dart-sass-is-stricter-than-libsass) |

---

## 3. The universal fix

Every node-sass binary error (`Cannot find module './build/Release/node-sass.node'`, `Missing binding`, `gyp ERR!`, `does not yet support your current environment`, `Unsupported runtime`) has the **same root cause**: node-sass ships a per-Node-major native binary, and the binary for your Node version does not exist (and never will). The fix is not to rebuild it — it is to stop using node-sass.

```bash
npm rm node-sass node-sass-chokidar
npm i -D sass
rm -rf node_modules package-lock.json
npm install
```

`node-sass-chokidar` is the CRA-era watch wrapper around node-sass. If it is in your `package.json`, it must go too — it has the same dead native dependency.

`package.json` devDependencies — before:

```jsonc
{
  "devDependencies": {
    "node-sass": "^9.0.0",
    "node-sass-chokidar": "^2.0.0"
  }
}
```

After:

```jsonc
{
  "devDependencies": {
    "sass": "^1.77.0"
  }
}
```

For the large majority of projects, `sass` is a drop-in: the `.scss`/`.sass` files compile unchanged and the build keeps working. If yours doesn't, it is one of two things: a **toolchain config** that names node-sass explicitly ([§4](#4-per-toolchain-migration)), or **sloppy syntax** node-sass tolerated and Dart Sass rejects ([§5](#5-strict-syntax-breakage-dart-sass-is-stricter-than-libsass)).

---

## 4. Per-toolchain migration

Every config below is copy-paste. Find your build tool.

### Plain npm scripts / node-sass CLI

The `sass` CLI uses `input:output` instead of `-o`, and a few flags are renamed.

Before (`package.json`):

```json
{
  "scripts": {
    "build:css": "node-sass src/ -o dist/ --output-style compressed",
    "watch:css": "node-sass src/ -o dist/ --watch --include-path node_modules"
  }
}
```

After:

```json
{
  "scripts": {
    "build:css": "sass src/:dist/ --style compressed --no-source-map",
    "watch:css": "sass src/:dist/ --watch --load-path=node_modules"
  }
}
```

Flag mapping:

| node-sass | Dart Sass (`sass`) |
|---|---|
| `node-sass src/ -o dist/` | `sass src/:dist/` |
| `--output-style compressed` | `--style compressed` |
| `--output-style expanded` | `--style expanded` (default) |
| `--watch` | `--watch` (unchanged) |
| `--include-path <dir>` | `--load-path=<dir>` |
| `--source-map true` | source maps emitted by default; disable with `--no-source-map` |
| `--recursive` | implicit for `dir:dir` |

### webpack + sass-loader

sass-loader auto-detects whichever implementation is installed, so removing `node-sass` and installing `sass` is usually enough. The two failure modes:

1. **`Cannot find module 'node-sass'`** — node-sass was uninstalled but `sass` is not installed, or sass-loader's `implementation` is hard-pinned to node-sass.
2. **`Node Sass version 9.0.0 is incompatible with ^4.0.0 || ^5.0.0 || ^6.0.0`** — sass-loader/node-sass version-matrix mismatch. Stop fighting the matrix; switch to `sass`.

sass-loader **v8** was the node-sass→dart-sass cutover release; **v10+ defaults to Dart Sass**. Pin the modern compiler API explicitly to also clear legacy-API deprecation warnings:

```js
// webpack.config.js
module.exports = {
  module: {
    rules: [
      {
        test: /\.s[ac]ss$/i,
        use: [
          'style-loader',
          'css-loader',
          {
            loader: 'sass-loader',
            options: {
              implementation: require('sass'),
              sassOptions: {
                api: 'modern-compiler', // or 'modern' on older sass-loader
              },
            },
          },
        ],
      },
    ],
  },
};
```

`devDependencies`: keep `sass-loader` (v14+ recommended), `sass`; remove `node-sass`. If you see `The legacy JS API is deprecated`, you are still on the legacy path — set `api: 'modern-compiler'` as above (use `'modern'` if your sass-loader is too old to know `'modern-compiler'`).

### Create React App

- **react-scripts ≥ 5 (CRA 5):** node-sass was removed from CRA in v5. Just:

  ```bash
  npm i -D sass
  ```

- **react-scripts < 5:** either bump to 5 (recommended) —

  ```bash
  npm i -D react-scripts@5 sass
  npm rm node-sass node-sass-chokidar
  ```

  — or, if `react-scripts` is pinned for other reasons, install `sass` and make sure **both** `node-sass` and `node-sass-chokidar` are removed. CRA's Sass plumbing prefers `sass` when present.

The `SASS_PATH` env var (e.g. `SASS_PATH=node_modules:src`) still works with `sass` for non-relative `@import`/`@use` resolution.

### Vite

Vite supports **only Dart Sass** — there is no node-sass code path. Literally:

```bash
npm i -D sass
```

No `vite.config` change required. On older Vite, silence the legacy-API deprecation warning:

```js
// vite.config.js
export default {
  css: {
    preprocessorOptions: {
      scss: {
        api: 'modern-compiler',
      },
    },
  },
};
```

### Vue CLI 3 / 4

Vue CLI's `sass-loader` defaults to node-sass on these older versions. Force Dart Sass in `vue.config.js`:

```js
// vue.config.js
const sass = require('sass');

module.exports = {
  css: {
    loaderOptions: {
      sass: {
        implementation: sass,
        sassOptions: {
          api: 'modern-compiler',
        },
      },
    },
  },
};
```

Add `sass` to `devDependencies`, remove `node-sass`:

```bash
npm i -D sass
npm rm node-sass
```

### Angular (@angular/cli)

Angular CLI has used **Dart Sass natively for years** — it never depended on node-sass. If `node-sass` is in your `package.json` it is dead weight (or a leftover from a custom non-CLI pipeline):

```bash
npm rm node-sass
```

Component and global styles compile with the built-in Dart Sass. Nothing else is required for modern Angular. If you have a custom webpack pipeline via `@angular-builders/custom-webpack`, follow the [webpack section](#webpack--sass-loader).

### gulp (gulp-sass)

`gulp-sass` **v5+ no longer bundles a Sass compiler** — you must supply one. Pass `sass` in:

Before:

```js
const sass = require('gulp-sass');

function styles() {
  return src('src/**/*.scss')
    .pipe(sass().on('error', sass.logError))
    .pipe(dest('dist'));
}
```

After:

```js
const sass = require('gulp-sass')(require('sass'));

function styles() {
  return src('src/**/*.scss')
    .pipe(sass().on('error', sass.logError))
    .pipe(dest('dist'));
}
```

```bash
npm i -D sass gulp-sass@latest
npm rm node-sass
```

### Next.js

Next.js has built-in Sass support that uses whichever `sass` package is installed. No config:

```bash
npm i -D sass
npm rm node-sass
```

No change to `next.config.js` is needed.

---

## 5. Strict-syntax breakage (Dart Sass is stricter than LibSass)

node-sass/LibSass silently force-parsed sloppy or non-standard syntax. Dart Sass adheres to the language spec and errors instead. These are real source changes, not config.

### `/deep/` and `>>>` deep selectors

```
Error: expected selector.
```

LibSass passed `/deep/` and `>>>` through; they were never valid Sass selectors. The combinators are also dead in modern browsers. Replace with the framework's scoped-style escape hatch:

- **Vue 2 SFC:** `::v-deep` (or `/deep/` → `::v-deep`)
- **Vue 3 SFC:** `:deep()` — e.g. `:deep(.child) { ... }`
- **Angular:** `::ng-deep` (still works; being phased out — prefer not piercing encapsulation)

### Slash division

```
Using / for division outside of calc() is deprecated and will be removed in Dart Sass 2.0.0.
```

In Dart Sass `/` is (almost always) CSS separator syntax, not division. Use the `sass:math` module:

Before:

```scss
.col { width: $container / 12; }
```

After:

```scss
@use 'sass:math';

.col { width: math.div($container, 12); }
```

Run the **official automated migrator** across the codebase instead of hand-editing:

```bash
npx sass-migrator division '**/*.scss'
```

Background and edge cases: <https://sass-lang.com/d/slash-div>

### `@import` deprecation

```
Sass @import rules are deprecated and will be removed in Dart Sass 3.0.0.
```

Migrate to the module system (`@use` / `@forward`). The automated migrator rewrites imports, namespaces members, and removes now-redundant files:

```bash
npx sass-migrator module '**/*.scss'
```

Migrate leaf files first, entrypoints last. Review the diff — the migrator namespaces previously-global members (e.g. `$color` → `variables.$color`).

### Non-standard syntax LibSass tolerated

node-sass accepted things the spec forbids. Dart Sass points at the exact line; hand-fix from the compile error:

- Double colon in declarations: `color:: #fff;` → `color: #fff;`
- `:nth-last-child()` / `:nth-child()` with an empty or malformed argument → supply a valid An+B argument.
- Interpolation that produced invalid selectors when node-sass guessed your intent — make the selector explicit.
- Unquoted strings containing characters that are now operators — quote them.

### Stricter path / URL resolution

Dart Sass resolves `@import`/`@use`/`url()` more strictly than LibSass's loose lookup. If previously-resolving imports now 404:

- CLI: add `--load-path=<dir>` (repeatable).
- JS API: pass `loadPaths: ['node_modules', 'src']` to `compile`/`compileString`.
- webpack/Vue: `sassOptions: { loadPaths: [...] }` (or the legacy `includePaths`).

---

## 6. Legacy JS API → modern API

This applies only if your code calls Sass **programmatically** (not via a loader/plugin).

`sass.render()` / `sass.renderSync()` is the **legacy JS API**: deprecated with runtime warnings since **Dart Sass 1.79.0**, and **removed in `sass` 2.0.0**. Migrate to `compile` / `compileString`.

Before (legacy):

```js
const sass = require('sass');

// from a file
const result = sass.renderSync({ file: 'styles/main.scss' });
fs.writeFileSync('out.css', result.css.toString());

// from a string
sass.render({ data: '$c: red; .a { color: $c; }' }, (err, result) => {
  if (err) throw err;
  fs.writeFileSync('out.css', result.css.toString());
});
```

After (modern):

```js
const sass = require('sass');

// from a file  (renderSync({ file }) -> compile(path))
const result = sass.compile('styles/main.scss');
fs.writeFileSync('out.css', result.css);

// from a string  (render({ data }) -> compileString(source))
const result2 = sass.compileString('$c: red; .a { color: $c; }');
fs.writeFileSync('out.css', result2.css);

// async variants
const r3 = await sass.compileAsync('styles/main.scss');
const r4 = await sass.compileStringAsync('$c: red; .a { color: $c; }');
```

Key shape changes:

- `result.css` is now a **string**, not a `Buffer` — drop `.toString()`.
- Options renamed: `includePaths` → `loadPaths`, `outputStyle` → `style`, `indentedSyntax` → `syntax: 'indented'`.
- `compileString` takes the source as the **first positional argument**, options second; there is no `data` key.
- Source maps: pass `{ sourceMap: true }`; the map is returned as `result.sourceMap` (an object, not a string).

---

## 7. Verify the migration worked

```bash
# 1. node-sass is gone from the tree (expect empty / "(empty)")
npm ls node-sass

# 2. the sass CLI is Dart Sass (expect a line containing "(Dart Sass ...)")
npx sass --version

# 3. clean install + build from scratch passes
rm -rf node_modules
npm ci
npm run build

# 4. no config still references node-sass
grep -rn "node-sass" . --include="*.js" --include="*.json" --include="*.ts" \
  --exclude-dir=node_modules
```

Checklist:

- [ ] `npm ls node-sass` returns nothing.
- [ ] `npx sass --version` reports Dart Sass.
- [ ] `node-sass` and `node-sass-chokidar` are absent from `package.json`.
- [ ] No `.js`/`.ts`/`.json` config file mentions `node-sass`.
- [ ] A clean `rm -rf node_modules && npm ci && npm run build` succeeds.
- [ ] **CI build cache cleared** — a stale cache can resurrect the old `node_modules` with node-sass and mask the migration.

---

## 8. Still stuck? Check the live status

Want to confirm node-sass is still dead, or check another dependency the same way? freshdeps tracks deprecation + the recommended replacement for npm/PyPI packages: [is node-sass still dead? →](https://freshdeps.vercel.app/npm/node-sass?ref=gh-nodesass)
