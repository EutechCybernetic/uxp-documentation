# Marketplace

The marketplace shares packages across iviva accounts. A package holds items: widgets, dashboards, Lucy models, connectors, and later reports, DX and IBMS items. One `.zip` with a `manifest.json`.

## How it fits together

```
 Developer ──► admin site / lucy-xp ──► Marketplace API ◄── iviva Marketplace app ◄── iviva users
   (upload)                              (store, review)     (browse, install, update, uninstall)
 Admin ─────► admin site ─────────────► (approve)
```

- **Admin site:** publishers upload versions. Admins review them.
- **lucy-xp:** the same publishing from a terminal or CI.
- **Marketplace API:** keeps packages and versions. Only approved versions are public.
- **iviva Marketplace app:** installs packages. Each item is installed by the app that owns its type. See [Item types](item-types.md).

## Version states

| State | Means | Next |
|---|---|---|
| `draft` | Uploaded, not sent for review. | Submit. Or upload the same version again to replace it. |
| `submitted` | Waiting for an admin. | Approve, reject, or the publisher withdraws it. |
| `approved` | Public. iviva accounts can install it. | Yank. |
| `rejected` | Sent back with a reason. | Fix and upload the same version again. |
| `withdrawn` | Taken back by the publisher. | Upload the same version again. |
| `yanked` | Pulled. Hidden from the store. The version number cannot be used again. | None. |

- Each new version must be higher than the latest approved one.
- An account updates only when a user chooses to. Nothing updates on its own.

## Roles

| Role | Who | Can |
|---|---|---|
| **Developer** | A user in the `developer` group. | See every package. Publish, submit and withdraw versions of packages they own or were given access to. Make publish keys. |
| **Admin** | A user in the `admin` group. | Everything a developer can, plus review, approve, reject and yank. Manage users, package access, categories, industries, widget categories, featured packages. Read the audit log. |

The user who uploads the first version of a package owns it. An admin can give other developers access.

## In this guide

- [Packages](packages.md): the zip, the manifest and the rules
- [Item types](item-types.md): how an app supports its items in packages
- [Publishing](publishing.md): the admin site, for developers and admins
- [Marketplace CLI](cli.md): publishing from a terminal or CI
- [From the old marketplace](old-marketplace.md)
