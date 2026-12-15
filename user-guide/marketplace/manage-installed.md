# Manage installed packages

## Installed

**Installed** lists every package on this account. Click one to open its panel.

The panel shows:

- **Facts:** version, install date, where it came from, the latest version and the set-up state.
- **What's inside:** each item and its state: **Installed**, **Kept** or **Failed**. **Changed here** marks items edited on this account since install.
- **Saved versions:** the versions installed on this account, with the date each was saved.
- **History:** every install, update, set-up and uninstall, with who did it and when.

**From** says where the package came from: **Marketplace**, **From a file** or **Old installer**.

- **Old installer:** add-ons installed before the new marketplace. They are copied in once, when the Marketplace app is installed on the account. Installing the app again adds no duplicates.

## Update and change version

| Action | What it does |
|---|---|
| **Update to x.y.z** | Installs the latest version. |
| **Change version** | Installs another published version, newer or older. |
| **Reinstall x.y.z** | Installs the same version again. Items you changed show **Keep mine** or **Replace**. |
| **Configure** | Opens the package's set-up screen again. |

Each one runs the same check and install as a new install.

**Updates** lists every installed package with a newer version. Click one to update it.

## Uninstall

1. Open the package and click **Uninstall**.
2. The check shows each item and what will happen to it:

| Option | Means |
|---|---|
| **Remove** | The item is deleted from the account. |
| **Make inactive** | A Lucy model stays but stops running. |
| **Keep** | The item stays. |

3. Some items can only be kept:
   - The item is in use. For example, a dashboard uses the package's widgets (old add-on widgets included), or records link to a model. The reason says what uses it.
   - The item was changed on this account since install.
   - Another installed package also installed it.
   - The item was on the account before the package.
4. **Force: also remove items that are in use** shows only with the permission to uninstall items in use.
5. Click **Uninstall**. Confirm, then type `uninstall`.
6. The summary shows what was **Removed**, **Made inactive**, **Kept** and **Failed**.

Data records are never deleted. Uninstalling a model never removes its records.

Uninstalling an **Old installer** package also removes its old installer record, so it is not copied in again.
