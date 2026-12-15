# Marketplace app

[LPVR-1420](https://eutech.atlassian.net/browse/LPVR-1420)

A new core app, **Marketplace**, installs packages from the new marketplace. It replaces the old add-on installer. User guide: [Marketplace](../../user-guide/marketplace/overview.md).

## What changed

- **New app at `/view/marketplace`.** Sections: Home, Browse, Installed, Updates, Install from a file, Build a package, Drafts.
- **Roles.** Open app, install, uninstall, force uninstall and build. **Administrator** has all of them. **User** can only open the app. Actions you lack are hidden.
- **Home.** Banner, featured packages, popular packages and how it works.
- **Browse.**
  - Cards or list.
  - Search, with filter chips for **Kind**, **Category**, **Industry** and **On this account**.
  - Card chips: **Installed x.y.z**, **Latest**, **Update x.y.z** and **Not set up**.
  - A package opens beside the list with its facts, about, screenshots, what's inside, what's new, needs, set-up, versions and details.
- **Install.**
  - A check step lists needed packages first, then each item.
  - Items already on the account offer **Replace** (default) or **Keep mine**.
  - A kept model that is inactive is turned on.
  - Blocked items say why, and the whole install is blocked.
  - Confirm, then type `install`. A reinstall asks for `reinstall`.
  - Progress shows live. The summary shows Added, Replaced, Kept yours and Already up to date.
  - A package with a set-up screen shows **One more step: set it up**.
  - A failed after-install action shows **Run again**.
- **Install from a file.** Drop a package `.zip`. The same check and install follow.
- **Installed.**
  - A list of installed packages, with **From**: Marketplace, From a file or Old installer. Packages installed with the old installer appear on their own.
  - Old add-ons are copied in once, when the Marketplace app is installed on the account. Running it again adds no duplicates.
  - The panel shows facts, what's inside with **Changed here** marks, saved versions and a **History** tab.
  - Actions: Update, Reinstall, Configure, Change version, Publish new version and Uninstall.
- **Updates.** Installed packages with a newer version. The menu shows the count.
- **Uninstall.**
  - Each item offers **Remove**, **Make inactive** (models) or **Keep**.
  - Items in use, changed since install, installed by another package, or there before the package can only be kept. The reason says why.
  - Widgets of old add-ons on a dashboard count as in use.
  - Uninstalling an old add-on also removes its old installer record. It does not come back.
  - **Force: also remove items that are in use** shows only with the force permission.
  - Confirm, then type `uninstall`. Data records are never deleted.
- **Build a package.**
  - Steps: Items, Details, Images, What changed, Check, Summary.
  - The Check step marks items **May hold a key** and **Not exported**. The Summary exports a `.zip`.
  - Each step saves a draft. **Drafts** lists them with **Draft** or **Exported** and the date. Delete removes a draft for everyone.
- **Export .zip.** Exports an installed package from the package panel.
- **Offline accounts.** Home and Browse say the marketplace is not available offline. Installed and Install from a file still work.
- **Dashboards.**
  - The widget drawer lists marketplace widgets, with marketplace widget categories.
  - Adding a widget that is not installed opens the install inside the dashboard.
  - After an install from a dashboard widget, the widget shows **Configure** (or the widget itself) without a page reload.
  - In edit mode, an add-on widget's **Install** and **Configure** buttons work. Its widget settings stay hidden until the add-on is installed and set up.
  - Without the Marketplace app, add-ons work as before: the old marketplace's add-ons and widgets in the drawer, categories, install screen and setup.
  - Installing an old add-on again turns its Lucy models back on.
- **Phones.**
  - Home is a list of sections. Each section opens full screen.
  - Browse shows rows. Form buttons sit at the bottom.
- **lucy-xp 0.4.0.** `lucy-xp marketplace` publishes packages from a terminal or CI. See [Marketplace CLI](../../v5/marketplace/cli.md). `lucy-xp --help` lists every command with one line each. `<command> --help` shows its usage and options.
- **Not supported yet.** Report, DX and IBMS items. A package with one is blocked with "<type> items are not supported yet."
