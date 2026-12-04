# Packages

A package is a `.zip` with `manifest.json` at its root.

## Make one

| Way | When |
|---|---|
| **Build a package** in the iviva Marketplace app | The items already exist on an account. See [Build a package](../../user-guide/marketplace/build-a-package.md). |
| `lucy-xp marketplace init` and `pack` | The package lives in a project folder in git. See [Marketplace CLI](cli.md). |
| By hand | Write `manifest.json`, add the files, zip it. |

## Layout

```
manifest.json
items/lucy.model/Weather.Model.json
items/lucy.connector/MET Norway.json
items/uxp-bundle/weather/bundle.json
items/uxp-bundle/weather/uxp.main.js
items/uxp.dashboard/dashboard.json
assets/thumbnail.png
assets/screenshot-1.png
CHANGELOG.md        what is new in this version (optional, 20 KB)
README.md           long description when the manifest has none (optional)
checksums.json      SHA-256 per file (optional, checked when present)
```

- Folders under `items/` are free. The manifest points to each file or folder.
- A widget bundle folder ends in `-bundle`, not `.bundle`. macOS shows a `.bundle` folder as one file.

## manifest.json

```json
{
    "manifestVersion": 1,
    "id": "weather",
    "version": "4.1.0",
    "title": "Weather",
    "shortDescription": "Today's weather and the week ahead on your dashboards.",
    "description": "Markdown. Shown on the package page.",
    "author": { "name": "eutech" },
    "publisher": "eutech",
    "license": "MIT",
    "categories": ["weather-updates"],
    "industries": ["commercial"],
    "tags": ["weather"],
    "thumbnail": "assets/thumbnail.png",
    "screenshots": ["assets/screenshot-1.png"],
    "requires": {
        "iviva": ">=5.3.0",
        "apps": [{ "name": "IBMS" }],
        "packages": [{ "id": "connector.met-norway", "version": ">=1.0.0" }]
    },
    "items": [
        { "type": "lucy.model", "id": "Weather", "file": "items/lucy.model/Weather.Model.json" },
        { "type": "uxp.bundle", "id": "weather", "folder": "items/uxp-bundle/weather" }
    ],
    "configuration": { "ui": "<moduleId>/ui/config", "required": true },
    "postInstallActions": [
        { "type": "modelsetting", "model": "Weather", "setting": "Units", "value": "metric" },
        { "type": "action", "model": "Weather", "action": "Refresh" }
    ],
    "legacy": { "useCaseId": "<old use case id>" }
}
```

### Fields

| Field | Required | Rule |
|---|---|---|
| `manifestVersion` | yes | `1`. |
| `id` | yes | 3 to 64 characters: `a-z`, `0-9`, `.`, `_`, `-`. Starts with a letter or digit. Never changes. |
| `version` | yes | Semantic version, e.g. `1.2.0`. Higher than the latest approved version. |
| `title` | yes | Up to 100 characters. |
| `shortDescription` | yes | Up to 300 characters. One line on the card. |
| `author.name` | yes | Who made it. |
| `items` | yes | At least one. See below. |
| `description` | | Markdown. Else `README.md`. |
| `publisher`, `license` | | Shown on the package page. |
| `categories`, `industries` | | Ids from the admin lists. An unknown id is a warning. |
| `tags` | | Up to 20. |
| `thumbnail`, `screenshots` | | Files under `assets/`. png, jpg, webp, svg or gif. Up to 2 MB each. Up to 10 screenshots. |
| `requires.iviva` | | Version range of iviva. Shown, not checked yet. |
| `requires.apps` | | Apps the account must have. A missing app blocks the whole install. |
| `requires.packages` | | Packages installed first, with a version range. |
| `configuration.ui` | | A uxp UI from the package's bundle. It opens after install as the set-up screen. The package shows **Not set up** until the screen is finished. |
| `configuration.required` | | Allowed. Not used by iviva yet. |
| `postInstallActions` | | Run after the items install. `modelsetting` sets a model setting. `action` runs a model action. |
| `legacy` | | Ids in the old marketplace, so old installs are matched. Set by the converter. |

No other fields are allowed.

### Items

| Field | Rule |
|---|---|
| `type` | A registered type. See [Item types](item-types.md). |
| `id` | The item's id on the account: model name, connector name, bundle id, dashboard id. |
| `file` or `folder` | Exactly one. |
| `title` | Optional. Shown in the install check. |
| `options` | Optional object, passed to the type's functions. |

## Rules

The marketplace checks every upload. `lucy-xp marketplace validate` runs the same checks.

- Zip up to 50 MB. Up to 200 MB and 5000 files unpacked. `manifest.json` up to 100 KB.
- No `..`, absolute or backslash paths. No file twice. `assets/_widgets/` is reserved.
- Every `file` and `folder` exists. JSON files parse.
- A widget bundle folder has `bundle.json` (with `id` and `author`) and `uxp.main.js`.
- A widget id that belongs to another package is refused.
- Text that looks like a password, key or token is a **warning**. The reviewer decides.
