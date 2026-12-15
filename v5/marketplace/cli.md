# Marketplace CLI

`lucy-xp marketplace` publishes packages to the iviva marketplace. It is made for CI/CD. Developers can also publish by hand from the marketplace admin site. It needs lucy-xp 0.4.0 or later.

```bash
npx lucy-xp marketplace            # all commands
npx lucy-xp marketplace <command> --help
```

## Sign in

The CLI signs in one of three ways, in this order:

1. `--key <key>` on the command.
2. The `LUCY_XP_PUBLISH_KEY` environment variable. Use this in CI.
3. A saved login from `lucy-xp marketplace login`.

| Command | What it does |
|---|---|
| `login` | Asks for your marketplace email and password. The password is not shown and never leaves your computer. A new user sets their own password the first time. The sign-in is kept for 30 days in `~/.lucy-xp/marketplace.json`. |
| `logout` | Forgets the saved sign-in. |
| `whoami` | Shows who you are signed in as, or which key is used, and checks that it works. |
| `keys create --name <name> [--days N]` | Makes a publish key. The secret shows once. Store it as a CI secret. Keys last 90 days by default, at most 365. |
| `keys list` | Lists your keys and when each was last used. |
| `keys revoke <keyId> [--yes]` | Revokes a key. Asks you to type `revoke`. |

- Key commands need a login. A publish key cannot make or revoke keys.
- Keys can also be made on the admin site, under **Publish keys**.
- The marketplace server is built into the CLI. It cannot be changed.

## Make a package from a project

A package can come from the **Build a package** page in iviva (a `.zip`), or from a project folder with the CLI.

```bash
cd my-add-on
npx lucy-xp marketplace init        # writes marketplace.json
npx lucy-xp marketplace pack        # writes <id>-<version>.zip
```

`init` reads what the project already has:

| From | Becomes |
|---|---|
| `package/package-template.json` | title, version, tags, set-up screen (`configUI`), post-install actions |
| `package/Summary.txt`, `package/Description.txt` | short description, description |
| `package/thumbnail.png` | thumbnail |
| `package/Changelog.md` | the "What's new" text |
| `bundle.json` + `dist/main.js` | the widgets and UI |
| `models/*.Model.json` | Lucy models |
| `connectorsRequired` | needed packages: `connector.<name>` |
| each `connectors/<name>.json` | its own package, in `connectors/<name>.marketplace.json` |

- An old add-on keeps its old id (the `bundle.json` id). New versions update the installs it already has.
- Connectors are separate packages. The add-on lists them as needed, and iviva installs them first.
- `init` keeps files that are already there. `--force` writes them again.

### `marketplace.json`

It is the package manifest, with paths inside the project. `pack` copies the files into the package layout.

```json
{
    "manifestVersion": 1,
    "id": "my-add-on",
    "version": "1.2.0",
    "title": "My add-on",
    "shortDescription": "One line for the store.",
    "author": { "name": "eutech" },
    "thumbnail": "package/thumbnail.png",
    "changelog": "package/Changelog.md",
    "items": [
        { "type": "uxp.bundle", "id": "my-add-on", "files": { "bundle.json": "bundle.json", "uxp.main.js": "dist/main.js" } },
        { "type": "lucy.model", "id": "MyModel", "file": "models/MyModel.Model.json" }
    ]
}
```

- `file`: one file. `files`: a name in the package mapped to a project path. `folder`: a whole folder.
- `thumbnail` and `screenshots`: images, up to 2 MB each.
- Raise `version` for each release. The marketplace refuses a version it already has.

## Check and publish

| Command | What it does |
|---|---|
| `validate <file.zip \| marketplace.json>` | Runs the marketplace checks on the server. Nothing is saved. Shows each error and warning. Exits with 1 on errors. |
| `publish <file.zip \| marketplace.json>` | Uploads a new version. `--submit` sends it for review. `--notes <text>` adds a comment for the reviewer (needs a login). `--skip-existing` treats a version already there, or one with nothing changed, as done. `--allow-unchanged` (admins only) publishes even when nothing changed. |
| `status <id> [--version v]` | Shows where the version is in review, with the reviewer's comments. |
| `versions <id>` | Lists every version and its state. |

- Without `--submit` the version is a draft. Submit it on the admin site.
- An admin approves or rejects it. Approved versions show in the store of every iviva account.

## CI

Publish every package in the repository on each run. Versions already there are skipped. A connector change needs a higher version in its own `marketplace.json`.

```bash
export LUCY_XP_PUBLISH_KEY=...    # from the CI secret store
npm run build
find . -name '*marketplace.json' -not -path '*/node_modules/*' \
  -exec npx lucy-xp marketplace publish {} --submit --skip-existing \;
```

## Where to go next

- [lucy-xp CLI](../../uxp/lucy-xp.md): the other commands
- [Publishing](../../uxp/publishing.md): uploading a bundle straight to one account
