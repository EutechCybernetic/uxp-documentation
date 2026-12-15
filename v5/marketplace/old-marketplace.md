# From the old marketplace

The new marketplace starts with what the old one has. Each old package comes over once, at its latest version. After that, every new version is published to the new marketplace only.

## Step 1: first versions (done once)

The marketplace team runs the converter. It reads the old marketplace and writes v5 package zips.

```bash
cd marketplace-aws/services && npm install
node scripts/export-old.js --out ~/marketplace-old
```

- Connectors go to `connectors/connector.<name>-<version>.zip`.
- Add-ons go to `add-ons/<id>-<version>.zip`. Only public add-ons, unless `--include-private`.
- `report.md` lists every package as ready, failed or skipped, with warnings.

What the converter keeps:

| Old | New |
|---|---|
| Latest version | The first version. `1.2` becomes `1.2.0`. Text with no number becomes `1.0.0`. |
| Use case id | The package id, in lower case. `legacy.useCaseId` keeps the old id. |
| Connector name | Package id `connector.<name>`. `legacy.connectorName` keeps the old name. |
| `connectorsRequired` | Needed packages, `connector.<name>` at `>=` its converted version. |
| Models, widgets, dashboard | Items. Mobile UI is left out: v5 does not support it. |
| `configUI`, `postInstallActions` | The set-up screen and after-install actions. |
| Thumbnail and screenshots | Images, when they can be fetched. |

Then:

1. Review every add-on zip and its warnings in `report.md`.
2. Publish them on the admin site or with `lucy-xp marketplace publish`.
3. An admin approves them.

Accounts that installed an old package see it in **Installed** as **Old installer**. It is matched to the new package by its id, so it can be updated from the marketplace.

## Accounts with old add-ons

- **Without the Marketplace app:** add-ons work as before. The widget drawer lists the old marketplace's add-ons and widgets with their categories. Installing from a dashboard uses the old install screen and set-up. Installing an old add-on again turns its Lucy models back on.
- **Installing the Marketplace app:** the account's old add-ons are copied into **Installed** once, as **Old installer**. Running the install again adds no duplicates.
- **With the Marketplace app:** the widget drawer lists marketplace widgets only, plus the widgets already installed. Widgets of installed old add-ons keep working on dashboards.

## Step 2: new versions

From now on, publish new versions to the new marketplace only.

- **Source in a project folder** (for example a use case repository): run `lucy-xp marketplace init` once. It keeps the old id, so it continues the same package. Raise `version` above the converted one. Then `publish`.
- **Items on an account:** open the installed package and use **Publish new version**, or **Build a package**. Use the same package id and a higher version.

The new version must be higher than the latest approved one.

## DX App Store

The DX App Store ships inside the IvivaDX app. The converter turns each store app into a `dx.app` package and each store package into a `dx.package` package.

```bash
cd marketplace-aws/services && npm install
node scripts/export-dx.js --dx <iviva.dx>/IvivaDX/4.0 --out ~/marketplace-dx
```

- Apps go to `apps/iviva.dx.<folder>-<version>.zip`. Packages go to `packages/iviva.dx.<type>-<version>.zip`.
- `report.md` lists every zip with its warnings.
- Use the IvivaDX version the accounts run. The item holds that version's store files.

What the converter keeps:

| Store | Package |
|---|---|
| Store row | `catalog.json` in the item. Install writes it back to the store table. |
| App, model, dashboard, data structure and report files | The same files at the same paths under the item folder. |
| App icon | The thumbnail, and `<icon>.b64` in the item. The installed app gets it. |
| Screenshots | Screenshots, up to 10 and 2 MB each. |
| Name, description, version, developer, license, category, tags | The same manifest fields. |
| `RequiredBaseApps` | `requires.apps`, with IvivaDX. |
| Background image | Left out. The marketplace has no place for it. |

Install runs the store's own installer, so a marketplace install gives the same result as a store install. It needs the IvivaDX version that has `DXMarketplace.py`.
