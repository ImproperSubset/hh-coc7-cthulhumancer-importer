# Contributing to Cthulhumancer Importer for CoC7.

This guide is for people who want to work on the module itself. If you just want to use it, see the [README](README.md).

## Reporting bugs.

Open an [issue](https://github.com/ImproperSubset/hh-coc7-cthulhumancer-importer/issues) with your Foundry VTT and CoC7 system versions, what you did, what you expected and what happened instead. Attach the Cthulhumancer export if you can. Errors from the browser console (F12) help a lot.

## Translations.

Each language is one file in [`static/lang/`](static/lang/). Edit it and open a pull request. `npm test` checks that every language file has exactly the same keys and `{placeholders}` as `en.json`, so a new key has to be added to all of them.

## Development.

The build reuses the CoC7 system's webpack scripts, which compile the module and write it directly into one or more Foundry VTT user data folders so you can test it live.

### Prerequisites.

- Node.js 20.19+, 22.13+ or 24+ (CI uses Node 24). The build alone runs on Node 20.9 or later; ESLint needs the newer versions.
- A local Foundry VTT installation with the CoC7 system the [README](README.md) names, for testing

### Setup.

```sh
npm ci         # install the exact dependency versions in package-lock.json
npm run init   # interactive: choose the Foundry VTT user data folder(s) to build into
```

`npm run init` asks for your Foundry VTT **user data** folder, the one that contains `Data/` (on Linux usually `~/.local/share/FoundryVTT`), and saves your choices to `fvtt.config.json`, which git ignores. You can register several folders, such as a v13 and a v14 install, and build into one or all of them.

### Build and test.

```sh
npm run build   # production build into <user data>/Data/modules/hh-coc7-cthulhumancer-importer
npm run watch   # development build that rebuilds on every change
npm run eslint  # lint the module, build scripts and tests
npm test        # run the unit tests with node:test
```

> **Note:** a production build **empties** `Data/modules/hh-coc7-cthulhumancer-importer` before writing to it. If that folder exists but doesn't contain a `module.json`, the build asks for confirmation first. Don't point it at a folder you care about.

After a build, reload Foundry VTT (F5) to pick up the changes.

### Tests.

The tests run under Node with no Foundry VTT runtime. `foundry.utils.duplicate` and `foundry.utils.setProperty` are replaced by equivalents, so they cover the logic that doesn't reach into Foundry or the system:

- `tests/cthulhumancer-importer.test.js`: recognizing an export, skill names, merging duplicate skills, which unspent skills are kept, the own language, skills the player added, gear names and word matching, the base era lookup on Pulp worlds and CoC ID priority, Tokenizer image names and folder settings, Pulp talent rules in the v13 and v14 effect formats, the system check, and the automatic maximum Sanity of the actor data.
- `tests/lang.test.js`: every language listed in `module.json` has the same keys and placeholders as `en.json`.

Matching against compendiums, creating the actor and the Actor Importer itself are tested in a running Foundry VTT world.

### Project layout.

```
hh-coc7-cthulhumancer-importer/
  module.js                        entry point: registers the hooks
  constants.js                     IDs, the import type and the system functions the module needs
  hooks/init.js                    adds the import type to the system's Actor Importer
  hooks/ready.js                   warns the Keeper when the system can't take the import type
  apps/cthulhumancer-importer.js   converts a Cthulhumancer export into a CoC7 investigator
static/
  module.json                      Foundry VTT manifest
  lang/*.json                      translations
scripts/, webpack.config.js        build scripts adapted from the CoC7 system
tests/                             node:test unit tests
```

### Continuous integration.

Every push to `main` and every pull request runs [`ci.yml`](.github/workflows/ci.yml): actionlint on the workflows, a [REUSE](https://reuse.software/) licensing check, ESLint, the tests and a production build.

## Releasing.

Versions are the CoC7 release the module is based on, then `hh` and a build number: `8.16.hh.1`, `8.16.hh.2`, then `8.17.hh.1` on 8.17. The importer and build scripts are adapted from that CoC7 release (see [LICENSING.md](LICENSING.md)). A release without a new CoC7 release bumps the build number.

For a new CoC7 release, compare the files adapted from the system between the two releases, in a clone of the CoC7 system, and carry over what applies:

```sh
git diff 8.16 8.17 -- coc7/apps/dholehouse-importer.js scripts/init.js scripts/webpack-config.js scripts/src/template-helpers.js .editorconfig eslint.config.js webpack.config.js
```

Then raise the CoC7 `minimum` and `verified` in `static/module.json` to the fork release for it, and release as `<release>.hh.1`.

1. Set the version in `package.json`, both top-level entries of `package-lock.json` and `static/module.json`, and commit. `npm version` rejects this version format, so edit the files directly.

   ```sh
   git commit -am "Release 8.16.hh.2"
   ```

2. Push, then publish a GitHub release whose tag is exactly the version (`8.16.hh.2`, no `v` prefix).

The [release workflow](.github/workflows/release.yml) runs the full CI check, fails if the tag doesn't match the version in both `package.json` and `static/module.json`, builds the module, sets the `download` URL in `module.json`, and attaches `module.json` and `module.zip` to the release. Foundry VTT's manifest URL points at the latest release's `module.json`, so users get the update automatically.
