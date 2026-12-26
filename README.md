# SpendLess DAW documentation

SpendLess is a free desktop app for organizing FL Studio projects on Windows and macOS. This repository contains the English and French guides published at [docs.spendlessdaw.app](https://docs.spendlessdaw.app).

| Get started | English | Français |
| --- | --- | --- |
| Overview | [SpendLess guides](https://docs.spendlessdaw.app/en/welcome) | [Guides SpendLess](https://docs.spendlessdaw.app/fr/welcome) |
| Installation | [Install SpendLess](https://docs.spendlessdaw.app/en/installation) | [Installer SpendLess](https://docs.spendlessdaw.app/fr/installation) |
| First project | [Import a project](https://docs.spendlessdaw.app/en/first-project) | [Importer un projet](https://docs.spendlessdaw.app/fr/first-project) |
| Updates | [Choose a channel](https://docs.spendlessdaw.app/en/updates) | [Choisir un canal](https://docs.spendlessdaw.app/fr/updates) |

[Download the stable app](https://spendlessdaw.app/download) for FL Studio. To try the [Ableton Live public beta](https://spendlessdaw.app/ableton-live), back up your projects and samples first and test with copies.

## Local development

Run these commands from the repository root with Node.js and npm installed. The [Mintlify CLI](https://www.mintlify.com/docs/cli/install) reads the navigation and site settings from [docs.json](docs.json).

```sh
npx mint dev --no-open
```

Open the address printed by the CLI. Check the same page in English and French. Run the following checks before submitting changes.

```sh
npx mint validate
npx mint broken-links --check-anchors --check-redirects --check-snippets
```

Keep the paths under [en/](en/) and [fr/](fr/) in sync. When you document an app change, check the [release notes](https://spendlessdaw.app/changelog) and distinguish the stable release from beta features. See [Contributing](CONTRIBUTING.md) for the editing workflow.
