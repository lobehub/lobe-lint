<a name="readme-top"></a>

# Changelog

### [Version 4.0.1](https://github.com/lobehub/lobe-lint/compare/v4.0.0...v4.0.1)

<sup>Released on **2026-12-01**</sup>

#### 🐛 Bug Fixes

- **stylelint-config**: Keep `overflow`, `overflow-x`, `overflow-y` and `resize` physical. `stylelint-use-logical-spec` 6 reports them and its autofix rewrites them to `overflow-block` / `overflow-inline` and `resize: block` / `inline`, which only Firefox supports, so `stylelint --fix` broke scrolling and resizing in Chrome and Safari.

#### ⚠️ Upgrade notes

- **Note:** besides the properties above, `stylelint-use-logical-spec` 6 (in 4.0.0) also converts viewport and container units (`vw` / `vh` → `vi` / `vb`, `cqw` / `cqh` → `cqi` / `cqb`), the `x` / `y` axes in `scroll()`, `view()`, `scroll-snap-type` and the timeline properties, `anchor-size(width | height)`, `position-area` sides and `@container (width)` queries to their logical forms. These are supported in current browsers and stay enabled.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's fixed

- **stylelint-config**: Keep overflow and resize physical ([9cd3116](https://github.com/lobehub/lobe-lint/commit/9cd3116))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 4.0.0](https://github.com/lobehub/lobe-lint/compare/v3.0.1...v4.0.0)

<sup>Released on **2026-12-01**</sup>

#### 🔧 Chores

- **deps**: Update all dependencies to their latest versions, including stylelint 18 and its configs (`stylelint-config-standard` 41, `stylelint-config-recommended` 19, `stylelint-config-clean-order` 10, `stylelint-order` 9, `stylelint-less` 5, `postcss-less` 8, `stylelint-use-logical-spec` 6), `eslint-plugin-unicorn` 80, `eslint-plugin-simple-import-sort` 14, `prettier-plugin-sh` 0.20, and the plugins bundled into `@lobehub/oxlint-config` (`@eslint-react/eslint-plugin` 5.30.7, `eslint-plugin-perfectionist` 5.14.0, `eslint-plugin-simple-import-sort` 14.0.0, `@stylexjs/eslint-plugin` 0.19.2, `eslint` 10.16.0 for the `eslint-core` rules). TypeScript stays on 6.x (typescript-eslint supports `<6.1.0`) and `zod-validation-error` stays on 4.x (`eslint-plugin-react-hooks` needs its `./v4` export).

#### 🐛 Bug Fixes

- **lint**: Require the Node.js versions stylelint 18 needs.

#### ⚠️ Upgrade notes

- **Breaking:** `@lobehub/stylelint-config` requires `stylelint` >= 18 and Node.js `^22.22.2 || ^24.15.0 || >=26.0.0` (also the `engines` of `@lobehub/lint`).
- **Breaking:** `@lobehub/stylelint-config` rules change with the new upstream configs. Added as errors: `at-charset-rule-no-invalid`, `block-no-redundant-nested-style-rules`, `color-function-alias-notation`, `container-name-pattern`, `layer-name-pattern`, `media-type-no-deprecated`, `nesting-selector-no-missing-scoping-root`, `no-invalid-position-declaration`, `property-no-deprecated`, `selector-no-deprecated`, `selector-no-invalid`, `selector-no-unmatchable`, `syntax-string-no-invalid`, `value-no-invalid`. Removed: `declaration-block-single-line-max-declarations`, `function-linear-gradient-no-nonstandard-direction`, `unit-no-unknown`. `function-no-unknown` is off, and `string-no-newline` ignores at-rule preludes and declaration values.
- **Breaking:** `@lobehub/oxlint-config` requires `oxlint` >= 1.95.0 and `oxlint-tsgolint` >= 7.0.2008; older Oxlint rejects the config. With `typeChecked`, `typescript/no-generated-empty-object-type`, `typescript/no-unsafe-class-instance-assignment` and `typescript/no-unsafe-enum-assignment` are errors. The React layers add `@eslint-react/web-api-no-leaked-intersection-observer` as a warning.
- **Note:** `@lobehub/eslint-config` enables the same rules at the same levels; `eslint-plugin-unicorn` 80 can report more for rules that were already on (for example `unicorn/no-immediate-mutation` now checks collections).

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's fixed

- **lint**: Require the Node.js versions stylelint 18 needs ([60c49f2](https://github.com/lobehub/lobe-lint/commit/60c49f2))

#### Chores

- **deps**: Update all dependencies ([02643b9](https://github.com/lobehub/lobe-lint/commit/02643b9))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 3.0.1](https://github.com/lobehub/lobe-lint/compare/v3.0.0...v3.0.1)

<sup>Released on **2026-11-01**</sup>

#### 🐛 Bug Fixes

- **oxlint-config**: Pin the bundled plugins to exact versions, so each release bundles the plugin versions it was tested with. The versions match 3.0.0 (`@eslint-react/eslint-plugin` 5.28.8, `eslint-plugin-perfectionist` 5.13.0, `eslint` 10.14.0 for the `eslint-core` rules); rule results do not change.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's fixed

- **oxlint-config**: Pin the bundled plugins to exact versions ([b1c930c](https://github.com/lobehub/lobe-lint/commit/b1c930c))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 3.0.0](https://github.com/lobehub/lobe-lint/compare/v2.1.7...v3.0.0)

<sup>Released on **2026-11-01**</sup>

#### ✨ Features

- **oxlint-config**: Add `@lobehub/oxlint-config`, the `@lobehub/eslint-config` rule set for Oxlint, generated from the ESLint modules. It installs neither `typescript` nor `eslint`; the JS plugins it needs are bundled.
- **oxlint-config**: Bundle ESLint's `no-restricted-imports` and `no-restricted-syntax` as the `eslint-core` plugin.
- **eslint-config**: Add the `stylex` option for `@stylexjs/eslint-plugin` rules (also in `@lobehub/oxlint-config`).
- **lint**: Export the Oxlint config from the ESM-only `@lobehub/lint/oxlint` subpath.
- **create-lint**: Add `--oxlint` to generate `oxlint.config.ts`.

#### 🐛 Bug Fixes

- **oxlint-config**: Enable override plugins at the root so later overrides can turn their rules off.

#### 📝 Documentation

- **misc**: Document the Oxlint config, the `stylex` option and the CSS-only stylelint config.
- **misc**: Sync Links with all nine LobeHub libraries.

#### ⚠️ Upgrade notes

- **Breaking:** `@lobehub/stylelint-config` no longer lints CSS-in-JS. `postcss-styled-syntax` (which installs `typescript`) is removed, so stylelint only checks `.css` and `.less`. Point `stylelint` globs at CSS/Less files (add `--allow-empty-input` if there are none), and lint StyleX styles with the `stylex` option instead.
- **New:** to move off ESLint, install `@lobehub/oxlint-config` and `oxlint`, and replace `eslint.config.mjs` with `oxlint.config.ts`. YAML, MDX and `regexp` rules are not ported. Rule ids in disable comments change where Oxlint names differ (`@typescript-eslint/*` → `typescript/*`, ESLint core restrictions → `eslint-core/*`).
- **Note:** importing the root of `@lobehub/lint` still loads the ESLint config and needs `eslint` and `typescript`. TypeScript-free setups import the individual `@lobehub/*-config` packages or `@lobehub/lint/oxlint`.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's improved

- **misc**: Add @lobehub/oxlint-config and drop the TypeScript dependency from lint configs ([84d5192](https://github.com/lobehub/lobe-lint/commit/84d5192))
- **type-check**: Switch to tsrs ([53a8d1f](https://github.com/lobehub/lobe-lint/commit/53a8d1f))

#### Documentation

- **misc**: Sync Links with all nine LobeHub libraries ([e488e1f](https://github.com/lobehub/lobe-lint/commit/e488e1f))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 2.1.7](https://github.com/lobehub/lobe-lint/compare/v2.1.6...v2.1.7)

<sup>Released on **2026-10-21**</sup>

#### ✨ Features

- **skill**: Check every workspace package in check-release.

#### 🐛 Bug Fixes

- **eslint-config**: Resolve zod-validation-error v4 for eslint-plugin-react-hooks.
- **eslint-config**: Allow `require()` in commonjs and rc config files.
- **eslint-config**: Report missing hook dependencies and other react-hooks violations once.
- **eslint-config**: Stop circular regex autofixes.
- **eslint-config**: Report un-aborted fetch requests as errors.
- **eslint-config**: Require typescript 5 or 6 as a peer.
- **semantic-release-config**: Show perf commits in release notes.
- **stylelint-config**: Leave transition and will-change values to the author.
- **create-lint**: Install typescript 6 instead of the latest 7.

#### 📝 Documentation

- **skill**: Document the zod-validation-error `./v4` load failure, release lock pitfalls and formatting after fixes.
- **misc**: List the react rules that changed in 2.1.6.
- **misc**: Document leaked fetch errors, deduped react-hooks rules and keeping typescript below 7.

#### ⚠️ Upgrade notes

- **Fix:** the config no longer fails with `ERR_PACKAGE_PATH_NOT_EXPORTED … zod-validation-error/v4` (react-compiler plugin dropped, `zod-validation-error ^4` pinned). pnpm lockfiles that already hold 3.5.4 still need `pnpm update zod-validation-error`.
- **Fix:** `.cjs` / rc / config files no longer fail `no-require-imports`; `unicorn/better-regex` off (fix cycle with `regexp/strict`); `perf` commits appear in release notes; `liberty/use-logical-spec` leaves `transition` / `will-change` alone; `check-release.mjs` checks workspace packages.
- **Changed:** react-hooks violations are reported once. The 9 `@eslint-react` copies (`error-boundaries`, `exhaustive-deps`, `purity`, `rules-of-hooks`, `set-state-in-effect`, `set-state-in-render`, `static-components`, `unsupported-syntax`, `use-memo`) are off; use `react-hooks/*` ids in disable comments.
- **Changed (new error):** `@eslint-react/web-api-no-leaked-fetch` is `error`. Abort the request on cleanup with an `AbortController`; the `let ignore = false` pattern from the React docs is a known false positive.
- **Changed:** `@lobehub/eslint-config` and `@lobehub/lint` require the peer `typescript >=5 <7` (was `>=5`, optional). TypeScript 7.0 has no JS API, so typescript-eslint cannot run on it; install `typescript@^6`. `create-lobe-lint` installs `typescript@^6`.
- **Docs:** 2.1.5 → 2.1.6 rule changes (`jsx-no-key-after-spread` etc.) and the upgrade steps above in [the migration guide](https://lint.lobehub.com/migration-v2).

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's improved

- **skill**: Check every workspace package in check-release ([8ed6aee](https://github.com/lobehub/lobe-lint/commit/8ed6aee))

#### What's fixed

- **create-lint**: Install typescript 6 instead of the latest 7 ([6f9db53](https://github.com/lobehub/lobe-lint/commit/6f9db53))
- **eslint-config**: Require typescript 5 or 6 as a peer ([6afb82d](https://github.com/lobehub/lobe-lint/commit/6afb82d))
- **eslint-config**: Report un-aborted fetch requests as errors ([31bc328](https://github.com/lobehub/lobe-lint/commit/31bc328))
- **eslint-config**: Report react-hooks violations once ([eb7eaf4](https://github.com/lobehub/lobe-lint/commit/eb7eaf4))
- **stylelint-config**: Leave transition and will-change values to the author ([b840cf8](https://github.com/lobehub/lobe-lint/commit/b840cf8))
- **semantic-release-config**: Show perf commits in release notes ([b28ffa2](https://github.com/lobehub/lobe-lint/commit/b28ffa2))
- **eslint-config**: Stop circular regex autofixes ([76009ee](https://github.com/lobehub/lobe-lint/commit/76009ee))
- **eslint-config**: Report missing hook dependencies once ([443a8ba](https://github.com/lobehub/lobe-lint/commit/443a8ba))
- **eslint-config**: Allow require() in commonjs and rc config files ([8c0e647](https://github.com/lobehub/lobe-lint/commit/8c0e647))
- **eslint-config**: Resolve zod-validation-error v4 for eslint-plugin-react-hooks ([1b3521b](https://github.com/lobehub/lobe-lint/commit/1b3521b))

#### Documentation

- **misc**: Keep typescript below 7 ([a507bd0](https://github.com/lobehub/lobe-lint/commit/a507bd0))
- **misc**: Document leaked fetch errors and deduped react-hooks rules ([1232c23](https://github.com/lobehub/lobe-lint/commit/1232c23))
- **skill**: Document release lock pitfalls and formatting after fixes ([a8e98a2](https://github.com/lobehub/lobe-lint/commit/a8e98a2))
- **misc**: List the react rules that changed in 2.1.6 ([4115c43](https://github.com/lobehub/lobe-lint/commit/4115c43))
- **skill**: Document the zod-validation-error ./v4 load failure ([df942b1](https://github.com/lobehub/lobe-lint/commit/df942b1))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 2.1.6](https://github.com/lobehub/lobe-lint/compare/v2.1.5...v2.1.6)

<sup>Released on **2026-10-21**</sup>

#### ✨ Features

- **lint**: Add commonjs `@lobehub/lint/release` and `@lobehub/lint/release-monorepo` entries.
- **lint**: Add commonjs `@lobehub/lint/changelog` entry.
- **misc**: ESLint 10, toolchain bump, and MDX plugin patch.
- **eslint-config**: Add MDX support to ESLint configuration.

#### 🐛 Bug Fixes

- **eslint-config**: Stop import-x/no-duplicates from merging into invalid type imports.
- **stylelint-config**: Keep css-in-js interpolations when fixing logical properties.
- **skill**: Always write `.releaserc.cjs` and verify it with getConfig.
- **skill**: Write `.changelogrc.cjs` and migrate workspace packages.
- **deps**: Upgrade dependencies and adapt eslint-config.

#### 📝 Documentation

- **misc**: Add docs site with rules explorer and refresh docs.
- **misc**: Add lobe-lint v2 migration skill.
- **skill**: Document semantic-release ignoring `.releaserc.mjs`, 2.1.5 autofixes, release notes and peer warnings.

#### ⚠️ Rule changes (added after the release)

2.1.6 upgrades `@eslint-react/eslint-plugin` from `^2.12.4` to `^5.8.1` (installs 5.28.x) and `eslint-plugin-react-hooks` from 5.2.0 to 7.1.1. Only `.jsx` / `.tsx` files are affected; no rule changed for `.js`, `.mjs`, `.cjs` or `.ts` files. New errors:

- `@eslint-react/jsx-no-key-after-spread` (replaces the `jsx-key-before-spread` warning): `<div {...props} key="x" />` → `<div key="x" {...props} />`. Not autofixable.
- `@eslint-react/jsx-no-children-prop-with-children`: an element with both a `children` prop and children content. Remove one (editor suggestion only).
- `@eslint-react/rules-of-hooks`: the same check as `react-hooks/rules-of-hooks` (still an error), so each violation is reported twice.

Renamed with the same level (disable comments with the old id become unused directives): `@eslint-react/dom/no-*` → `dom-no-*`, `dom/no-namespace` → `jsx-no-namespace`, `rsc/function-definition` → `rsc-function-definition`, `web-api/no-leaked-*` → `web-api-no-leaked-*`, `naming-convention/*` → `naming-convention-*`. New warnings: the React Compiler rules of `react-hooks` 7 and their `@eslint-react` counterparts, `jsx-no-children-prop`, `jsx-no-leaked-dollar`, `jsx-no-leaked-semicolon`, `web-api-no-leaked-fetch`, `web-api-no-leaked-intersection-observer`. Full list: [migration guide](https://lint.lobehub.com/migration-v2).

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's improved

- **lint**: Add commonjs @lobehub/lint/release entries ([4f5d2a8](https://github.com/lobehub/lobe-lint/commit/4f5d2a8))
- **lint**: Add commonjs @lobehub/lint/changelog entry ([7eb9d7e](https://github.com/lobehub/lobe-lint/commit/7eb9d7e))
- **misc**: ESLint 10, toolchain bump, and MDX plugin patch ([73813e4](https://github.com/lobehub/lobe-lint/commit/73813e4))
- **eslint-config**: Add MDX support to ESLint configuration ([70bca28](https://github.com/lobehub/lobe-lint/commit/70bca28))

#### What's fixed

- **eslint-config**: Stop import-x/no-duplicates from merging into invalid type imports ([0a1dc91](https://github.com/lobehub/lobe-lint/commit/0a1dc91))
- **stylelint-config**: Keep css-in-js interpolations when fixing logical properties ([67c5269](https://github.com/lobehub/lobe-lint/commit/67c5269))
- **skill**: Always write .releaserc.cjs and verify it with getConfig ([f7fbacc](https://github.com/lobehub/lobe-lint/commit/f7fbacc))
- **skill**: Write .releaserc.cjs when semantic-release is below 22 ([d1b6c74](https://github.com/lobehub/lobe-lint/commit/d1b6c74))
- **skill**: Write .changelogrc.cjs and migrate workspace packages ([09db266](https://github.com/lobehub/lobe-lint/commit/09db266))
- **deps**: Upgrade dependencies and adapt eslint-config ([a25a984](https://github.com/lobehub/lobe-lint/commit/a25a984))

#### Documentation

- **misc**: Check the resolved cosmiconfig before keeping .releaserc.mjs ([90570ed](https://github.com/lobehub/lobe-lint/commit/90570ed))
- **skill**: Document semantic-release ignoring .releaserc.mjs ([5a88f33](https://github.com/lobehub/lobe-lint/commit/5a88f33))
- **skill**: Document 2.1.5 autofix, release-notes and peer warnings ([2d6bd56](https://github.com/lobehub/lobe-lint/commit/2d6bd56))
- **misc**: Drop default-export codemod from v2 migration skill ([180a0d6](https://github.com/lobehub/lobe-lint/commit/180a0d6))
- **misc**: Add lobe-lint v2 migration skill ([add4f16](https://github.com/lobehub/lobe-lint/commit/add4f16))
- **misc**: Add docs site with rules explorer and refresh docs ([66c0e8f](https://github.com/lobehub/lobe-lint/commit/66c0e8f))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 2.1.5](https://github.com/lobehub/lobe-lint/compare/v2.1.4...v2.1.5)

<sup>Released on **2026-02-14**</sup>

#### ⚠ BREAKING CHANGES

- **eslint-config**: Ban default export.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's improved

- **eslint-config**: Ban default export ([63c720e](https://github.com/lobehub/lobe-lint/commit/63c720e))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 2.1.4](https://github.com/lobehub/lobe-lint/compare/v2.1.3...v2.1.4)

<sup>Released on **2026-02-13**</sup>

#### 🔧 Chores

- **eslint-config**: Change fixStyle option for TypeScript configuration from inline-type-imports to separate-type-imports.
- **eslint-config**: Update dependencies to latest versions.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### Chores

- **eslint-config**: Change fixStyle option for TypeScript configuration from inline-type-imports to separate-type-imports ([9bfcb3d](https://github.com/lobehub/lobe-lint/commit/9bfcb3d))
- **eslint-config**: Update dependencies to latest versions ([648c330](https://github.com/lobehub/lobe-lint/commit/648c330))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 2.1.3](https://github.com/lobehub/lobe-lint/compare/v2.1.2...v2.1.3)

<sup>Released on **2026-02-12**</sup>

#### ✨ Features

- **eslint-config**: Add new ESLint rules for object shorthand and useless rename.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's improved

- **eslint-config**: Add new ESLint rules for object shorthand and useless rename ([288ca31](https://github.com/lobehub/lobe-lint/commit/288ca31))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 2.1.2](https://github.com/lobehub/lobe-lint/compare/v2.1.1...v2.1.2)

<sup>Released on **2026-02-12**</sup>

#### ✨ Features

- **git-hooks**: Add YAML file support to ESLint linting rules.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's improved

- **git-hooks**: Add YAML file support to ESLint linting rules ([3818f8d](https://github.com/lobehub/lobe-lint/commit/3818f8d))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 2.1.1](https://github.com/lobehub/lobe-lint/compare/v2.1.0...v2.1.1)

<sup>Released on **2026-02-11**</sup>

#### ✨ Features

- **eslint-config**: Add YAML support to ESLint configuration.
- **eslint-config**: Add ESLint type generation scripts and update configuration.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's improved

- **eslint-config**: Add YAML support to ESLint configuration ([ae2afbd](https://github.com/lobehub/lobe-lint/commit/ae2afbd))
- **eslint-config**: Add ESLint type generation scripts and update configuration ([33464af](https://github.com/lobehub/lobe-lint/commit/33464af))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

## [Version 2.1.0](https://github.com/lobehub/lobe-lint/compare/v2.0.3...v2.1.0)

<sup>Released on **2026-02-11**</sup>

#### ✨ Features

- **eslint-config**: Enhance console logging rules and update glob patterns.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's improved

- **eslint-config**: Enhance console logging rules and update glob patterns ([e6131a1](https://github.com/lobehub/lobe-lint/commit/e6131a1))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 2.0.3](https://github.com/lobehub/lobe-lint/compare/v2.0.2...v2.0.3)

<sup>Released on **2026-02-10**</sup>

#### 🔧 Chores

- **eslint-config**: Disable consistent-type-specifier-style rule.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### Chores

- **eslint-config**: Disable consistent-type-specifier-style rule ([dc20cc5](https://github.com/lobehub/lobe-lint/commit/dc20cc5))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 2.0.2](https://github.com/lobehub/lobe-lint/compare/v2.0.1...v2.0.2)

<sup>Released on **2026-02-09**</sup>

#### ✨ Features

- **eslint-config**: Disable various unicorn rules for improved flexibility.
- **create-lint**: Add ignore files generation with interactive option.

#### 🐛 Bug Fixes

- **misc**: Use inline type imports in test fixtures to match eslint config.

#### 📝 Documentation

- **misc**: Fix link formatting and remove redundant back-to-top sections in README.
- **misc**: Fix link formatting and remove redundant back-to-top sections in README.
- **misc**: Add LICENSE file and fix formatting in README.
- **misc**: Clean up README by removing shield section.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's improved

- **eslint-config**: Disable various unicorn rules for improved flexibility ([ea84f0b](https://github.com/lobehub/lobe-lint/commit/ea84f0b))
- **create-lint**: Add ignore files generation with interactive option ([c681a72](https://github.com/lobehub/lobe-lint/commit/c681a72))

#### What's fixed

- **misc**: Use inline type imports in test fixtures to match eslint config ([b66ad55](https://github.com/lobehub/lobe-lint/commit/b66ad55))

#### Documentation

- **misc**: Fix link formatting and remove redundant back-to-top sections in README ([812743a](https://github.com/lobehub/lobe-lint/commit/812743a))
- **misc**: Fix link formatting and remove redundant back-to-top sections in README ([3e3afc3](https://github.com/lobehub/lobe-lint/commit/3e3afc3))
- **misc**: Add LICENSE file and fix formatting in README ([3b1ccc5](https://github.com/lobehub/lobe-lint/commit/3b1ccc5))
- **misc**: Clean up README by removing shield section ([e9e69ac](https://github.com/lobehub/lobe-lint/commit/e9e69ac))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 2.0.1](https://github.com/lobehub/lobe-lint/compare/v2.0.0...v2.0.1)

<sup>Released on **2026-02-06**</sup>

#### ✨ Features

- **misc**: Add VSCode settings support to CLI and update README.

#### 📝 Documentation

- **misc**: Add Quick Start section for CLI tool in README.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's improved

- **misc**: Add VSCode settings support to CLI and update README ([2622dd8](https://github.com/lobehub/lobe-lint/commit/2622dd8))

#### Documentation

- **misc**: Add Quick Start section for CLI tool in README ([0fbc471](https://github.com/lobehub/lobe-lint/commit/0fbc471))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

## [Version 2.0.0](https://github.com/lobehub/lobe-lint/compare/v1.26.3...v2.0.0)

<sup>Released on **2026-02-05**</sup>

Includes the `v2.0.0-beta.1` to `v2.0.0-beta.10` pre-releases.

#### ⚠ BREAKING CHANGES

- **misc**: v2 - Migrate to monorepo with ESLint 9 flat config.

#### ✨ Features

- **misc**: Add git hooks configuration support to create-lint.

#### 🔧 Chores

- **misc**: Enhance dependency installation logging in CLI.
- **misc**: Update ESLint import and TypeScript configurations for inline type imports.
- **misc**: Revise ESLint unicorn configuration and add new test fixtures.
- **misc**: Update ESLint unicorn configuration to disable require-module-specifiers rule.
- **misc**: Add ESLint comments configuration to enhance linting rules.
- **misc**: Update ESLint unicorn configuration to prefer immutable array methods.
- **misc**: Remove 'no-missing-end-of-source-newline' rule from stylelint configuration.
- **misc**: Update ESLint React configuration to disable no-leaked-conditional-rendering rule.
- **misc**: Enhance ESLint configuration to include glob patterns for config files.
- **misc**: Update GitHub Actions workflow to use pnpm for dependency management.
- **misc**: Update import paths to include file extensions in semantic-release-config.
- **misc**: Update release workflow to conditionally publish with beta tag and adjust branch filter in test workflow.
- **misc**: Refactor release script in package.json to include commit message and tag formatting.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's improved

- **misc**: Add git hooks configuration support to create-lint ([10f5cf2](https://github.com/lobehub/lobe-lint/commit/10f5cf2))
- **misc**: v2 - Migrate to monorepo with ESLint 9 flat config ([5420303](https://github.com/lobehub/lobe-lint/commit/5420303)) ([#80](https://github.com/lobehub/lobe-lint/pull/80))

#### Chores

- **misc**: Enhance dependency installation logging in CLI ([914caa6](https://github.com/lobehub/lobe-lint/commit/914caa6))
- **misc**: Update ESLint import and TypeScript configurations for inline type imports ([5af5ba7](https://github.com/lobehub/lobe-lint/commit/5af5ba7))
- **misc**: Revise ESLint unicorn configuration and add new test fixtures ([47c98d8](https://github.com/lobehub/lobe-lint/commit/47c98d8))
- **misc**: Update ESLint unicorn configuration to disable require-module-specifiers rule ([87f56f5](https://github.com/lobehub/lobe-lint/commit/87f56f5))
- **misc**: Add ESLint comments configuration to enhance linting rules ([488cc7e](https://github.com/lobehub/lobe-lint/commit/488cc7e))
- **misc**: Update ESLint unicorn configuration to prefer immutable array methods ([fffa19b](https://github.com/lobehub/lobe-lint/commit/fffa19b))
- **misc**: Remove 'no-missing-end-of-source-newline' rule from stylelint configuration ([4384444](https://github.com/lobehub/lobe-lint/commit/4384444))
- **misc**: Update ESLint React configuration to disable no-leaked-conditional-rendering rule ([aaf2c16](https://github.com/lobehub/lobe-lint/commit/aaf2c16))
- **misc**: Enhance ESLint configuration to include glob patterns for config files ([cfc7a48](https://github.com/lobehub/lobe-lint/commit/cfc7a48))
- **misc**: Update GitHub Actions workflow to use pnpm for dependency management ([3b28ec7](https://github.com/lobehub/lobe-lint/commit/3b28ec7))
- **misc**: Update import paths to include file extensions in semantic-release-config ([7b66fe7](https://github.com/lobehub/lobe-lint/commit/7b66fe7))
- **misc**: Update release workflow to conditionally publish with beta tag and adjust branch filter in test workflow ([adc151a](https://github.com/lobehub/lobe-lint/commit/adc151a))
- **misc**: Refactor release script in package.json to include commit message and tag formatting ([033aa8b](https://github.com/lobehub/lobe-lint/commit/033aa8b))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 1.26.3](https://github.com/lobehub/lobe-lint/compare/v1.26.2...v1.26.3)

<sup>Released on **2025-11-24**</sup>

#### 🐛 Bug Fixes

- **misc**: Lock stylelint-config-clean-order.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's fixed

- **misc**: Lock stylelint-config-clean-order ([94fdd95](https://github.com/lobehub/lobe-lint/commit/94fdd95))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 1.26.2](https://github.com/lobehub/lobe-lint/compare/v1.26.1...v1.26.2)

<sup>Released on **2025-05-27**</sup>

#### 💄 Styles

- **misc**: Update eslint rule.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### Styles

- **misc**: Update eslint rule ([164daa0](https://github.com/lobehub/lobe-lint/commit/164daa0))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 1.26.1](https://github.com/lobehub/lobe-lint/compare/v1.26.0...v1.26.1)

<sup>Released on **2025-04-02**</sup>

#### 🐛 Bug Fixes

- **misc**: Fix jsx.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's fixed

- **misc**: Fix jsx ([84bb801](https://github.com/lobehub/lobe-lint/commit/84bb801))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

## [Version 1.26.0](https://github.com/lobehub/lobe-lint/compare/v1.25.7...v1.26.0)

<sup>Released on **2025-04-02**</sup>

#### ✨ Features

- **misc**: Support decorators in prettier.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's improved

- **misc**: Support decorators in prettier ([dc17b98](https://github.com/lobehub/lobe-lint/commit/dc17b98))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 1.25.7](https://github.com/lobehub/lobe-lint/compare/v1.25.6...v1.25.7)

<sup>Released on **2025-01-31**</sup>

#### 🐛 Bug Fixes

- **misc**: Fix deps.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's fixed

- **misc**: Fix deps ([97595b3](https://github.com/lobehub/lobe-lint/commit/97595b3))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 1.25.6](https://github.com/lobehub/lobe-lint/compare/v1.25.5...v1.25.6)

<sup>Released on **2025-01-31**</sup>

#### 🐛 Bug Fixes

- **misc**: Fix deps.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's fixed

- **misc**: Fix deps ([167c501](https://github.com/lobehub/lobe-lint/commit/167c501))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 1.25.5](https://github.com/lobehub/lobe-lint/compare/v1.25.4...v1.25.5)

<sup>Released on **2025-01-09**</sup>

#### 💄 Styles

- **misc**: Update react/self-closing-comp.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### Styles

- **misc**: Update react/self-closing-comp ([de3850c](https://github.com/lobehub/lobe-lint/commit/de3850c))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 1.25.4](https://github.com/lobehub/lobe-lint/compare/v1.25.3...v1.25.4)

<sup>Released on **2025-01-09**</sup>

#### 🐛 Bug Fixes

- **misc**: Fix json order.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's fixed

- **misc**: Fix json order ([d8463ae](https://github.com/lobehub/lobe-lint/commit/d8463ae))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 1.25.3](https://github.com/lobehub/lobe-lint/compare/v1.25.2...v1.25.3)

<sup>Released on **2025-01-07**</sup>

#### 🐛 Bug Fixes

- **misc**: Fix @typescript-eslint/eslint-plugin.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's fixed

- **misc**: Fix @typescript-eslint/eslint-plugin ([7c4a12e](https://github.com/lobehub/lobe-lint/commit/7c4a12e))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 1.25.2](https://github.com/lobehub/lobe-lint/compare/v1.25.1...v1.25.2)

<sup>Released on **2025-01-07**</sup>

#### 🐛 Bug Fixes

- **misc**: Fix eslint.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's fixed

- **misc**: Fix eslint ([9e73db0](https://github.com/lobehub/lobe-lint/commit/9e73db0))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 1.25.1](https://github.com/lobehub/lobe-lint/compare/v1.25.0...v1.25.1)

<sup>Released on **2025-01-07**</sup>

#### 🐛 Bug Fixes

- **misc**: Fix eslint.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's fixed

- **misc**: Fix eslint ([562abca](https://github.com/lobehub/lobe-lint/commit/562abca))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

## [Version 1.25.0](https://github.com/lobehub/lobe-lint/compare/v1.24.4...v1.25.0)

<sup>Released on **2025-01-07**</sup>

#### ✨ Features

- **misc**: Update Remark.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's improved

- **misc**: Update Remark ([78eec46](https://github.com/lobehub/lobe-lint/commit/78eec46))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 1.24.4](https://github.com/lobehub/lobe-lint/compare/v1.24.3...v1.24.4)

<sup>Released on **2024-08-09**</sup>

#### 🐛 Bug Fixes

- **misc**: Fix eslint-plugin-unused-imports.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's fixed

- **misc**: Fix eslint-plugin-unused-imports ([8bf0f43](https://github.com/lobehub/lobe-lint/commit/8bf0f43))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 1.24.3](https://github.com/lobehub/lobe-lint/compare/v1.24.2...v1.24.3)

<sup>Released on **2024-07-01**</sup>

#### 🐛 Bug Fixes

- **misc**: Fix eslint.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's fixed

- **misc**: Fix eslint ([e97b167](https://github.com/lobehub/lobe-lint/commit/e97b167))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 1.24.2](https://github.com/lobehub/lobe-lint/compare/v1.24.1...v1.24.2)

<sup>Released on **2024-07-01**</sup>

#### 🐛 Bug Fixes

- **misc**: Fix stylelint.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's fixed

- **misc**: Fix stylelint ([13b8d9c](https://github.com/lobehub/lobe-lint/commit/13b8d9c))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 1.24.1](https://github.com/lobehub/lobe-lint/compare/v1.24.0...v1.24.1)

<sup>Released on **2024-07-01**</sup>

#### 🐛 Bug Fixes

- **misc**: Fix stylelint.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's fixed

- **misc**: Fix stylelint ([a64d63e](https://github.com/lobehub/lobe-lint/commit/a64d63e))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

## [Version 1.24.0](https://github.com/lobehub/lobe-lint/compare/v1.23.4...v1.24.0)

<sup>Released on **2024-07-01**</sup>

#### ✨ Features

- **misc**: Add stylelint-use-logical-spec.

#### 🐛 Bug Fixes

- **misc**: Fix deps.

#### 💄 Styles

- **misc**: Update value-no-vendor-prefix in stylelint.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's improved

- **misc**: Add stylelint-use-logical-spec ([861ecb8](https://github.com/lobehub/lobe-lint/commit/861ecb8))

#### What's fixed

- **misc**: Fix deps ([08169dd](https://github.com/lobehub/lobe-lint/commit/08169dd))

#### Styles

- **misc**: Update value-no-vendor-prefix in stylelint ([050b93f](https://github.com/lobehub/lobe-lint/commit/050b93f))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 1.23.4](https://github.com/lobehub/lobe-lint/compare/v1.23.3...v1.23.4)

<sup>Released on **2024-04-30**</sup>

#### 🐛 Bug Fixes

- **misc**: Lock [@typescript-eslint](https://github.com/typescript-eslint).

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's fixed

- **misc**: Lock [@typescript-eslint](https://github.com/typescript-eslint) ([00c796f](https://github.com/lobehub/lobe-lint/commit/00c796f))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 1.23.3](https://github.com/lobehub/lobe-lint/compare/v1.23.2...v1.23.3)

<sup>Released on **2024-04-08**</sup>

#### 🐛 Bug Fixes

- **misc**: Fix eslint rule.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's fixed

- **misc**: Fix eslint rule ([8e82b19](https://github.com/lobehub/lobe-lint/commit/8e82b19))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 1.23.2](https://github.com/lobehub/lobe-lint/compare/v1.23.1...v1.23.2)

<sup>Released on **2024-04-08**</sup>

#### 🐛 Bug Fixes

- **misc**: Fix eslint config.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's fixed

- **misc**: Fix eslint config ([13a80a4](https://github.com/lobehub/lobe-lint/commit/13a80a4))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 1.23.1](https://github.com/lobehub/lobe-lint/compare/v1.23.0...v1.23.1)

<sup>Released on **2024-04-08**</sup>

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

## [Version 1.23.0](https://github.com/lobehub/lobe-lint/compare/v1.22.0...v1.23.0)

<sup>Released on **2024-04-03**</sup>

#### ✨ Features

- **misc**: Update deps.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's improved

- **misc**: Update deps ([82db000](https://github.com/lobehub/lobe-lint/commit/82db000))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

## [Version 1.22.0](https://github.com/lobehub/lobe-lint/compare/v1.21.0...v1.22.0)

<sup>Released on **2024-03-05**</sup>

#### ✨ Features

- **misc**: Update changelog config.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's improved

- **misc**: Update changelog config ([0080ab9](https://github.com/lobehub/lobe-lint/commit/0080ab9))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

## [Version 1.21.0](https://github.com/lobehub/lobe-lint/compare/v1.20.0...v1.21.0)

<sup>Released on **2023-11-16**</sup>

#### ✨ Features

- **misc**: Add new function "remarkGfmHighlight" for modifying "blockquote" nodes.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's improved

- **misc**: Add new function "remarkGfmHighlight" for modifying "blockquote" nodes ([e0cd845](https://github.com/lobehub/lobe-lint/commit/e0cd845))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

## [Version 1.20.0](https://github.com/lobehub/lobe-lint/compare/v1.19.0...v1.20.0)

<sup>Released on **2023-11-16**</sup>

#### ✨ Features

- **misc**: Add function to highlight specific blockquote nodes in Markdown.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's improved

- **misc**: Add function to highlight specific blockquote nodes in Markdown ([a17a894](https://github.com/lobehub/lobe-lint/commit/a17a894))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

## [Version 1.19.0](https://github.com/lobehub/lobe-lint/compare/v1.18.1...v1.19.0)

<sup>Released on **2023-11-16**</sup>

#### ✨ Features

- **misc**: Update dependencies and modify code in TypeScript files.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's improved

- **misc**: Update dependencies and modify code in TypeScript files ([0786757](https://github.com/lobehub/lobe-lint/commit/0786757))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 1.18.1](https://github.com/lobehub/lobe-lint/compare/v1.18.0...v1.18.1)

<sup>Released on **2023-09-21**</sup>

#### 🐛 Bug Fixes

- **misc**: Fix remark-gfm deps.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's fixed

- **misc**: Fix remark-gfm deps ([1e1408f](https://github.com/lobehub/lobe-lint/commit/1e1408f))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

## [Version 1.18.0](https://github.com/lobehub/lobe-lint/compare/v1.17.0...v1.18.0)

<sup>Released on **2023-09-17**</sup>

#### ✨ Features

- **misc**: Update remark setting.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's improved

- **misc**: Update remark setting ([c457ae0](https://github.com/lobehub/lobe-lint/commit/c457ae0))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

## [Version 1.17.0](https://github.com/lobehub/lobe-lint/compare/v1.16.0...v1.17.0)

<sup>Released on **2023-09-05**</sup>

#### ✨ Features

- **misc**: Update remark plugins.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's improved

- **misc**: Update remark plugins ([25232f8](https://github.com/lobehub/lobe-lint/commit/25232f8))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

## [Version 1.16.0](https://github.com/lobehub/lobe-lint/compare/v1.15.2...v1.16.0)

<sup>Released on **2023-09-04**</sup>

#### ✨ Features

- **misc**: Update eslint with umiji/lint.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's improved

- **misc**: Update eslint with umiji/lint ([fe602c3](https://github.com/lobehub/lobe-lint/commit/fe602c3))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 1.15.2](https://github.com/lobehub/lobe-lint/compare/v1.15.1...v1.15.2)

<sup>Released on **2023-08-25**</sup>

#### 🐛 Bug Fixes

- **misc**: Fix error.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's fixed

- **misc**: Fix error ([570fcd4](https://github.com/lobehub/lobe-lint/commit/570fcd4))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 1.15.1](https://github.com/lobehub/lobe-lint/compare/v1.15.0...v1.15.1)

<sup>Released on **2023-08-25**</sup>

#### 💄 Styles

- **misc**: Update ESLint rules for TypeScript project.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### Styles

- **misc**: Update ESLint rules for TypeScript project ([56314d0](https://github.com/lobehub/lobe-lint/commit/56314d0))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

## [Version 1.15.0](https://github.com/lobehub/lobe-lint/compare/v1.14.0...v1.15.0)

<sup>Released on **2023-08-25**</sup>

#### ✨ Features

- **misc**: Add new dependencies and update ESLint configuration.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's improved

- **misc**: Add new dependencies and update ESLint configuration ([1d92c16](https://github.com/lobehub/lobe-lint/commit/1d92c16))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

## [Version 1.14.0](https://github.com/lobehub/lobe-lint/compare/v1.13.0...v1.14.0)

<sup>Released on **2023-08-25**</sup>

#### ✨ Features

- **misc**: Add TypeScript, Jest, and React dependencies and plugins.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's improved

- **misc**: Add TypeScript, Jest, and React dependencies and plugins ([898dbc9](https://github.com/lobehub/lobe-lint/commit/898dbc9))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

## [Version 1.13.0](https://github.com/lobehub/lobe-lint/compare/v1.12.0...v1.13.0)

<sup>Released on **2023-07-13**</sup>

#### ✨ Features

- **misc**: Add export statement for semanticReleaseMonoRepo, modify options object and export in semantic-release/index.ts, and create semantic-release/monorepo.ts file with imported options and new configuration object.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's improved

- **misc**: Add export statement for semanticReleaseMonoRepo, modify options object and export in semantic-release/index.ts, and create semantic-release/monorepo.ts file with imported options and new configuration object ([e46cd6c](https://github.com/lobehub/lobe-lint/commit/e46cd6c))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

## [Version 1.12.0](https://github.com/lobehub/lobe-lint/compare/v1.11.0...v1.12.0)

<sup>Released on **2023-07-09**</sup>

#### ✨ Features

- **eslint**: Add "unicorn/switch-case-braces" rule with warning level.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's improved

- **eslint**: Add "unicorn/switch-case-braces" rule with warning level ([3dddf3d](https://github.com/lobehub/lobe-lint/commit/3dddf3d))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

## [Version 1.11.0](https://github.com/lobehub/lobe-lint/compare/v1.10.0...v1.11.0)

<sup>Released on **2023-07-09**</sup>

#### ✨ Features

- **misc**: Update prettier dependency and add eslint rules.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's improved

- **misc**: Update prettier dependency and add eslint rules ([1715d85](https://github.com/lobehub/lobe-lint/commit/1715d85))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

## [Version 1.10.0](https://github.com/lobehub/lobe-lint/compare/v1.9.0...v1.10.0)

<sup>Released on **2023-07-09**</sup>

#### ✨ Features

- **eslint**: Add warnings for "no-empty", "unicorn/explicit-length-check", and "unicorn/no-empty-file" rules.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's improved

- **eslint**: Add warnings for "no-empty", "unicorn/explicit-length-check", and "unicorn/no-empty-file" rules ([51c8ce6](https://github.com/lobehub/lobe-lint/commit/51c8ce6))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

## [Version 1.9.0](https://github.com/lobehub/lobe-lint/compare/v1.8.2...v1.9.0)

<sup>Released on **2023-07-08**</sup>

#### ✨ Features

- **eslint**: Update coding conventions rules in "index.ts".

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's improved

- **eslint**: Update coding conventions rules in "index.ts" ([aee57d1](https://github.com/lobehub/lobe-lint/commit/aee57d1))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 1.8.2](https://github.com/lobehub/lobe-lint/compare/v1.8.1...v1.8.2)

<sup>Released on **2023-07-07**</sup>

#### 🐛 Bug Fixes

- **eslint**: Rm env from abbreviations.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's fixed

- **eslint**: Rm env from abbreviations ([2d04f48](https://github.com/lobehub/lobe-lint/commit/2d04f48))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 1.8.1](https://github.com/lobehub/lobe-lint/compare/v1.8.0...v1.8.1)

<sup>Released on **2023-07-07**</sup>

#### 🐛 Bug Fixes

- **eslint**: Add ProcessEnv to abbreviations list.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's fixed

- **eslint**: Add ProcessEnv to abbreviations list ([1a471a6](https://github.com/lobehub/lobe-lint/commit/1a471a6))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

## [Version 1.8.0](https://github.com/lobehub/lobe-lint/compare/v1.7.5...v1.8.0)

<sup>Released on **2023-06-16**</sup>

#### ✨ Features

- **eslint**: Add new rules for unicorn/no-array-for-each and unicorn/no-null, update eslint config.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's improved

- **eslint**: Add new rules for unicorn/no-array-for-each and unicorn/no-null ([124cd9c](https://github.com/lobehub/lobe-lint/commit/124cd9c))
- **eslint**: Update eslint config ([58594d6](https://github.com/lobehub/lobe-lint/commit/58594d6))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 1.7.5](https://github.com/lobehub/lobe-lint/compare/v1.7.4...v1.7.5)

<sup>Released on **2023-06-16**</sup>

#### ♻ Code Refactoring

- **eslint**: Update unicorn/prevent-abbreviations rule.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### Code refactoring

- **eslint**: Update unicorn/prevent-abbreviations rule ([054255a](https://github.com/lobehub/lobe-lint/commit/054255a))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 1.7.4](https://github.com/lobehub/lobe-lint/compare/v1.7.3...v1.7.4)

<sup>Released on **2023-06-16**</sup>

#### ♻ Code Refactoring

- **eslint**: Remove custom abbreviation rule.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### Code refactoring

- **eslint**: Remove custom abbreviation rule ([7301e47](https://github.com/lobehub/lobe-lint/commit/7301e47))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 1.7.3](https://github.com/lobehub/lobe-lint/compare/v1.7.2...v1.7.3)

<sup>Released on **2023-06-16**</sup>

#### 💄 Styles

- **prettier**: Add new Prettier rules.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### Styles

- **prettier**: Add new Prettier rules ([6eaf48f](https://github.com/lobehub/lobe-lint/commit/6eaf48f))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 1.7.2](https://github.com/lobehub/lobe-lint/compare/v1.7.1...v1.7.2)

<sup>Released on **2023-06-16**</sup>

#### 💄 Styles

- **eslint**: Update eslint rules for unicorn/prevent-abbreviations.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### Styles

- **eslint**: Update eslint rules for unicorn/prevent-abbreviations ([847d6a2](https://github.com/lobehub/lobe-lint/commit/847d6a2))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 1.7.1](https://github.com/lobehub/lobe-lint/compare/v1.7.0...v1.7.1)

<sup>Released on **2023-06-16**</sup>

#### ♻ Code Refactoring

- **eslint**: Update ESLint rules and remove unused rules.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### Code refactoring

- **eslint**: Update ESLint rules and remove unused rules ([f8009fe](https://github.com/lobehub/lobe-lint/commit/f8009fe))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

## [Version 1.7.0](https://github.com/lobehub/lobe-lint/compare/v1.6.1...v1.7.0)

<sup>Released on **2023-06-16**</sup>

#### ✨ Features

- **eslint**: Add eslint-plugin-unicorn and related rules.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's improved

- **eslint**: Add eslint-plugin-unicorn and related rules ([90c6ddd](https://github.com/lobehub/lobe-lint/commit/90c6ddd))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 1.6.1](https://github.com/lobehub/lobe-lint/compare/v1.6.0...v1.6.1)

<sup>Released on **2023-06-16**</sup>

#### ♻ Code Refactoring

- **eslint-config**: Remove unused eslint plugins and rules.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### Code refactoring

- **eslint-config**: Remove unused eslint plugins and rules ([4568381](https://github.com/lobehub/lobe-lint/commit/4568381))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

## [Version 1.6.0](https://github.com/lobehub/lobe-lint/compare/v1.5.1...v1.6.0)

<sup>Released on **2023-06-16**</sup>

#### ✨ Features

- **eslint**: Add new plugins and rules.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's improved

- **eslint**: Add new plugins and rules ([d73cee2](https://github.com/lobehub/lobe-lint/commit/d73cee2))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### [Version 1.5.1](https://github.com/lobehub/lobe-lint/compare/v1.5.0...v1.5.1)

<sup>Released on **2023-06-13**</sup>

#### 🐛 Bug Fixes

- **changelog**: Fix changelog config typo.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's fixed

- **changelog**: Fix changelog config typo ([75fb106](https://github.com/lobehub/lobe-lint/commit/75fb106))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

## Version 1.5.0

<sup>Released on **2023-06-11**</sup>

#### ✨ Features

- **changelog**: Add displayTypes options.
- **config**: Add release rules for minor, patch and major releases based on commit type.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's improved

- **changelog**: Add displayTypes options ([16faf66](https://github.com/lobehub/lobe-lint/commit/16faf66))
- **config**: Add release rules for minor, patch and major releases based on commit type ([61224b6](https://github.com/lobehub/lobe-lint/commit/61224b6))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

## Version 1.4.0

<sup>Released on **2023-06-11**</sup>

#### ♻ Code Refactoring

- **misc**: Update config files to import from dist directory.

#### ✨ Features

- **config**: Add release rules for minor, patch and major releases based on commit type.
- **semantic-release**: Update configs.
- **misc**: Update config, update config \[force release].

#### 🐛 Bug Fixes

- **semantic-release**: Fix semantic-release config.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### Code refactoring

- **misc**: Update config files to import from dist directory ([dac1221](https://github.com/lobehub/lobe-lint/commit/dac1221))

#### What's improved

- **config**: Add release rules for minor, patch and major releases based on commit type ([dabb122](https://github.com/lobehub/lobe-lint/commit/dabb122))
- **semantic-release**: Update configs ([738941a](https://github.com/lobehub/lobe-lint/commit/738941a))
- **misc**: Update config ([2f282fa](https://github.com/lobehub/lobe-lint/commit/2f282fa))
- **misc**: Update config \[force release] ([96a8483](https://github.com/lobehub/lobe-lint/commit/96a8483))

#### What's fixed

- **semantic-release**: Fix semantic-release config ([43a4858](https://github.com/lobehub/lobe-lint/commit/43a4858))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

## Version 1.3.0

<sup>Released on **2023-06-10**</sup>

#### ✨ Features

- **misc**: Update changelog config.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's improved

- **misc**: Update changelog config ([158674c](https://github.com/lobehub/lobe-lint/commit/158674c))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### Version 1.2.1

<sup>Released on **2023-06-09**</sup>

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

## Version 1.2.0

<sup>Released on **2023-06-09**</sup>

#### ✨ Features

- **eslint**: Add eslint-plugin-unused-imports.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's improved

- **eslint**: Add eslint-plugin-unused-imports ([0eb0f4d](https://github.com/lobehub/lobe-lint/commit/0eb0f4d))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### Version 1.1.2

<sup>Released on **2023-06-08**</sup>

#### 💄 Styles

- **misc**: Add image file extensions to .prettierignore and add download count badge to README.md.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### Styles

- **misc**: Add image file extensions to .prettierignore and add download count badge to README.md ([555c532](https://github.com/lobehub/lobe-lint/commit/555c532))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### Version 1.1.1

<sup>Released on **2023-06-08**</sup>

#### 💄 Styles

- **misc**: Prettier.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### Styles

- **misc**: Prettier ([93e7a39](https://github.com/lobehub/lobe-lint/commit/93e7a39))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

## Version 1.1.0

<sup>Released on **2023-06-08**</sup>

#### ✨ Features

- **ignore**: Better ignore file.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's improved

- **ignore**: Better ignore file ([aa7f702](https://github.com/lobehub/lobe-lint/commit/aa7f702))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

### Version 1.0.1

<sup>Released on **2023-06-06**</sup>

#### 🐛 Bug Fixes

- **misc**: Prettier.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's fixed

- **misc**: Prettier ([f2eb10d](https://github.com/lobehub/lobe-lint/commit/f2eb10d))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>

## Version 1.0.0

<sup>Released on **2023-06-06**</sup>

#### ✨ Features

- **misc**: Add lints config.

<br/>

<details>
<summary><kbd>Improvements and Fixes</kbd></summary>

#### What's improved

- **misc**: Add lints config ([3e56232](https://github.com/lobehub/lobe-lint/commit/3e56232))

</details>

<div align="right">

[![](https://img.shields.io/badge/-BACK_TO_TOP-151515?style=flat-square)](#readme-top)

</div>
