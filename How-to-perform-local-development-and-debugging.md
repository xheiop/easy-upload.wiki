easy-upload is built with Vite and [vite-plugin-monkey](https://github.com/lisonge/vite-plugin-monkey). The code is TypeScript and the UI uses Preact.

## Requirements

- Node.js 20 or later
- Yarn 4: run `corepack enable`, and `yarn` then uses the version pinned by the repository
- Tampermonkey or Violentmonkey in your browser

## Running the development build

1. Run `yarn install` to install the dependencies
2. Run `yarn dev`. On macOS and Windows the browser opens the install page of the development build; elsewhere, open the address printed in the terminal
3. Disable the released easy-upload in your script manager so the two do not run at once

The development build loads its code from the local dev server. Changes under `src/`, including `src/config/*.yaml` and `src/i18n/*.yaml`, are rebuilt automatically; reload the page to see them.

Some sites' Content-Security-Policy blocks code loaded from localhost. The [Disable-CSP](https://github.com/lisonge/Disable-CSP) extension works around this; turn it on only while debugging.

## Commands

| Command | What it does |
| --- | --- |
| `yarn dev` | Start the dev server |
| `yarn test --run` | Run all tests once (`yarn test` watches) |
| `yarn test <file> --run` | Run a single test file |
| `yarn lint` | Run ESLint |
| `yarn coverage` | Write a test coverage report |
| `yarn site-config --raw <file> --name <SiteName>` | Validate a site config and fetch its icon |
| `yarn icon <SiteName>` | Refetch the icon of a site config |
| `yarn support` | Update `SUPPORTED.md` after adding or removing a site config |
| `yarn commit` | Write a conventional commit message with commitizen (runs `git add -A` first) |
| `yarn build` | Build the release script into `dist/`. You rarely need it locally, and **must not commit changes to `dist/`** |

For example, to run only the Douban tests:

```bash
yarn test src/common/movie/tests/douban.test.ts --run
```

[[How to Add Unsupported Sites|How-to-Add-Unsupported-Sites]] explains `yarn site-config`.

## Committing

- Run `yarn lint` and `yarn test --run` before you push
- husky sets up git hooks: on commit and push, lint-staged runs ESLint and the related tests on the changed files, and commitlint checks that the commit message follows [Conventional Commits](https://www.conventionalcommits.org/), e.g. `fix(target): ...` or `feat(config): ...`

## Code layout

| Directory | Contents |
| --- | --- |
| `src/source/info-extractors/` | Read torrent info from source torrent pages, per site or engine |
| `src/target/target-filler/` | Fill in the upload forms of target sites |
| `src/config/*.yaml` | Site configs, compiled to `src/config.json` at build time |
| `src/components/` | The torrent page panel and the settings panel |
| `src/common/` | Shared code: Douban, IMDb, TMDB, MediaInfo, image hosts |
| `src/i18n/*.yaml` | UI strings (Chinese, English, Korean) |

Extractors and fillers are picked from a registry: each class implements `canHandle()` and has a `priority`, and the highest-priority match wins. [AGENTS.md](https://github.com/xheiop/easy-upload/blob/master/AGENTS.md) describes the whole flow from source to target.
