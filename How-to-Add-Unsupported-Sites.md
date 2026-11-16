> **Important:** The hand-written YAML guide in older versions of this wiki is out of date: field names and tag keys have changed. Use this page and the documents in the repository instead.

Since 7.1.0, issues requesting support for a new site are no longer accepted. New sites come in as pull requests that **you have tested on the site yourself**. An AI coding assistant (Claude Code, Codex, Cursor, GitHub Copilot, Gemini CLI, ...) can write the site config, or you can write it by hand.

This page is an overview. The two documents in the repository are authoritative:

- [CONTRIBUTING-en.md](https://github.com/xheiop/easy-upload/blob/master/CONTRIBUTING-en.md): the whole process, from capturing the page config to opening the pull request
- [scripts/site-config/rules.md](https://github.com/xheiop/easy-upload/blob/master/scripts/site-config/rules.md): the raw config format, and the fields, values and mapping rules of a site config

## Before you start

- An account on the site with access to its torrent upload page
- Tampermonkey or Violentmonkey with the latest easy-upload installed
- Node.js 20 or later and Yarn (`corepack enable`)
- A fork and clone of the repository, with `yarn install` run in it

## Process

### 1. Capture the raw config of the upload page

Open the site's torrent upload page and click the green `[EASY-UPLOAD]Export page config` button at the bottom right. The raw config is copied to your clipboard. Save it as `<SiteName>.raw.yaml` in the repository root; git ignores `*.raw.yaml`, so it cannot be committed by accident.

The raw config only records the form's field names, selectors, dropdown options and labels. It contains no passkey, hidden field values or other account data.

The button only appears on sites easy-upload cannot transfer to yet, on pages whose path contains `upload` or `/torrents/create`. If the upload page's URL is not covered by `match` in `vite.config.js`, the script does not run there; add a pattern first.

### 2. Write the site config

Open your AI coding assistant in the repository and ask something like:

```text
Follow scripts/site-config/rules.md to write src/config/<SiteName>.yaml from <SiteName>.raw.yaml. Validate it with yarn site-config and fix every error.
```

The repository ships a `site-config` skill at `.agents/skills/site-config/` (Claude Code loads it through `.claude/skills/site-config`), and tools that read `AGENTS.md` find the guide too. Point any other tool at `scripts/site-config/rules.md` first.

The site name becomes the key shown in the UI and saved in users' settings, so it is hard to change later. Follow the style of the existing names in `src/config/`, such as `HDHome`, `PTer` or `qingwa`.

### 3. Validate

```bash
yarn site-config --raw <SiteName>.raw.yaml --name <SiteName>
```

The validator checks that every selector and dropdown value in the config exists in the raw config, fetches the site icon and writes `src/config/<SiteName>.yaml` back. Fix every `✗` error, and go through every `!` warning and `# TODO` comment.

### 4. Test on the real site

1. Run `yarn dev` and install the development build (see [[How to perform local development and debugging|How-to-perform-local-development-and-debugging]]). Disable the released easy-upload while testing
2. Tick the new site under "Enable sites for transfer" in the easy-upload settings
3. Open a torrent page on a supported site and transfer it to the new site
4. Check every field on the upload page: title, subtitle, description, IMDb/Douban link, MediaInfo, torrent file, and the category, medium, codec, audio codec, resolution, area, team, anonymous and tag controls
5. Test at least one movie and one TV series. If the site has categories for 4K, Blu-ray discs, remuxes and so on, test those too
6. You do not have to publish anything. When a field is wrong, fix the config, reload the upload page and test again. Run step 3 once more at the end

### 5. Open the pull request

- Commit `src/config/<SiteName>.yaml` and any other change the site really needs (a `match` pattern in `vite.config.js`, a custom filler or extractor). You can run `yarn support` to update `SUPPORTED.md`
- Do not commit `dist/easy-upload.user.js`; `yarn build` rewrites it
- Use [Conventional Commits](https://www.conventionalcommits.org/) for the commit message, e.g. `feat(config): add <SiteName> site config`
- Fill in the pull request template: the torrents you tested with, screenshots of the filled upload form, and the raw config

New-site pull requests without a test record will not be merged.

## Things to get right

rules.md has the full rules. These are the points most often gotten wrong.

**Use the semantic keys.** Keys in a `map` must be easy-upload's internal values: `movie`, `tv`, `tvPack`, `documentary`, `cartoon` for categories, and `chinese_audio`, `cantonese_audio`, `chinese_subtitle`, `diy`, `hdr`, `hdr10_plus`, `dolby_vision` for tags. The `chineseAudio`, `HDR10+` and `DolbyVision` keys from the old wiki example are no longer used.

**Combined categories use intersection.** Many NexusPHP sites put type, medium and resolution in one category dropdown, such as "Movies Remux 1080p". easy-upload intersects the arrays of the category, videoType, resolution and other maps to find the one category value:

- For an attribute that has its own dropdown, the **first element** of the array is that dropdown's value, followed by every category value that implies the attribute. Example: `1080p: ['2', '414', '420']`, where `'2'` is the resolution dropdown's value and the rest are category values whose text contains 1080p.
- For an attribute without its own dropdown, leave out `selector` and give only the `map`.

**When in doubt, leave it out.** If you are not sure what an option means, do not map it; add a `# TODO:` comment saying what is unclear. A wrong mapping is worse than a missing one.

**Start from existing configs.** `PTHome.yaml` (one dropdown per attribute), `HDHome.yaml` (combined categories), `Blutopia.yaml` (UNIT3D), plus other configs of the same engine that use the same field names.

## Sites that need custom code

Sites on standard engines such as NexusPHP or UNIT3D usually need only the YAML. If the form or the torrent page behaves differently, write a filler in `src/target/target-filler/` or an extractor in `src/source/info-extractors/` that extends the base class and registers itself. [AGENTS.md](https://github.com/xheiop/easy-upload/blob/master/AGENTS.md) describes the architecture.
