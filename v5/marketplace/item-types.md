# Item types

Every item in a package has a type, such as `lucy.model` or `ibms.equipment-template`. The app that owns the type installs it. The Marketplace app only calls that app's functions.

**To make your app's items work in packages, build 6 functions.** List and Export are optional. Without them the builder cannot pick your items, but packages that hold them still install.

## Status in 5.3.0

| Type | Owner app | Functions | In packages |
|---|---|---|---|
| `lucy.model` | Lucy (core) | all 6 | ✅ |
| `lucy.connector` | Lucy (core) | all 6 | ✅ |
| `uxp.bundle` (widgets and UI) | UXP (core) | all 6 | ✅ |
| `uxp.dashboard` | UXP (core) | all 6 | ✅ |
| `report.bold` | CRReport | none | ❌ blocked |
| `dx.app`, `dx.package` | IvivaDX | check, install, uninstallOptions, uninstall | ✅ install only |
| `ibms.equipment-template`, `ibms.point-template`, `ibms.graphic-page` | IBMS | none | ❌ blocked |

DX items are the DX App Store's apps and packages. Install runs the store's own installer on the files in the package. The builder cannot pick them: they have no List or Export.

A type without functions is registered but blocked. A package with such an item cannot be installed: the check says "<type> items are not supported yet." The builder cannot pick it either.

## The 6 functions

| Function | Called when | Changes the account |
|---|---|---|
| **List** | The builder shows items to pick. | No |
| **Export** | The builder exports an item into a package. | No |
| **Check** | Before install, update or reinstall. | No |
| **Install** | The user installs. | Yes |
| **UninstallOptions** | Before uninstall. | No |
| **Uninstall** | The user uninstalls. | Yes |

All 6 are PyScripts services in your app. Each takes one dict and returns a dict, or a list of dicts for List. Use the import and export services your app already has.

### List

Items on this account, for the builder's picker.

- In: `{}`
- Out: `[{ id, title, kind? }]`
- `kind` goes into the item's `options` when one type has more than one source. Connectors use `rest` and `type`.

### Export

One item, as text your Install takes back.

- In: `{ itemId, options, localRef }`
- Out: `{ file: <text> }` for a one-file item.
- Or `{ files: <JSON text of { "<path>": "<text>" }> }` for a folder item.
- Export then Install must give the same item. That is the test.

### Check

Is the item here, and can it be installed?

- In: `{ itemId, options, definition }` for a one-file item, or `{ itemId, options, files }` for a folder item.
- Out: `{ installed, localRef, reasons, changed? }`

| Field | Means |
|---|---|
| `installed` | The item exists on this account now. |
| `localRef` | Its key on this account. |
| `reasons` | Text for each reason it cannot be installed. Any reason blocks the install. |
| `changed` | Optional. True when it differs in a way the file checksum cannot see, for example an inactive model. |

The Marketplace app then decides:

| Result | When |
|---|---|
| Block | Check gave a reason, or the account does not have the type's app. |
| Add | `installed` is false. |
| Already up to date | The marketplace installed it, the files are the same and `changed` is not true. |
| On this account | It exists and differs, or someone made it by hand. The user picks **Keep mine** or **Replace**. Install runs only for **Replace**. |

### Install

Create or replace the item.

- In: Check's input, plus `{ packageId, version }`.
- Out: `{ status: 'installed', localRef }`.
- On failure, raise an error with a clear message. The user sees it on that item.

### UninstallOptions

What can uninstall do with this item?

- In: `{ itemId, localRef }`
- Out: `{ safe, usedBy, options, default }`

| Field | Means |
|---|---|
| `usedBy` | `[{ type, id, title }]`. What still uses the item. Not empty means the item is kept. |
| `options` | Some of `remove`, `hide`, `inactivate`, `keep`. Only what is safe now. |
| `default` | The safest option. |
| `safe` | True when `usedBy` is empty. |

### Uninstall

Run the option the user picked.

- In: `{ itemId, localRef, packageId, option, force, keepData }`
- Out: `{ status, reason? }`. Status is `removed`, `hidden`, `inactive` or `kept`.
- `force` is `true` only for users allowed to uninstall items in use.
- `keepData` is always `true`. Never delete data records.

## Folder items

An item with `folder` in the manifest gets all its files at once.

- Check and Install get `files`: JSON text of `{ "<path>": "<text>" }`. Paths are relative to the item folder and use `/`.
- Files are text only. Ship a binary file (an icon) as base64, for example `icon.png.b64`, and decode it in Install.
- Reject a path that starts with `/`, holds `:` or has a `..` part.

```python
import Newtonsoft.Json
import System
JObject = Newtonsoft.Json.Linq.JObject


def read_files(args):
    files = JObject.Parse(arg(args, 'files') or '{}')
    out = {}
    for prop in JObject.Properties(files):
        name = xstr(prop.Name)
        if name.startswith('/') or ':' in name or '..' in name.split('/'):
            raise Exception('Unsafe path in the package: ' + name)
        text = xstr(files[prop.Name])
        out[name] = System.Convert.FromBase64String(text) if name.endswith('.b64') else text
    return out
```

### Your importer reads from disk?

Write the files to a temp folder, point your importer at it, and delete the folder after. Never write into your app's folder.

```python
root = System.IO.Path.Combine(System.IO.Path.GetTempPath(), 'myapp-marketplace', System.Guid.NewGuid().ToString('N'))
try:
    # write each file under root, then run the importer on root
    pass
finally:
    System.IO.Directory.Delete(root, True)
```

If the importer finds its files through one shared function, add an optional source folder to that function. Normal imports pass nothing and work as before. IvivaDX does this: `DXCommon.GetFilePath` reads from the folder named in the `IvivaDX.StoreSource` temp data while a marketplace install runs. See `IvivaDX/4.0/PyScripts/DXMarketplace.py`.

## Pitfalls

- **Check the result after Install.** Some importers catch their own errors and return as if all went well. After the import, look the item up. Raise an error if it is missing.
- **Roles still apply.** Install runs as the user who clicked Install. Your importer's role checks run too. After an app upgrade adds roles, run `sdm <account> inituserroles <app>`, or the install is refused.
- **Account limits still apply.** For example, a DX app with more fields than the account's DX field limit fails. Report it as an error, not as installed.
- **JObject methods in IronPython.** `JObject` is a dynamic object. `x.DeepClone()` looks for a JSON property called `DeepClone` and gets `None`. Call methods through the type: `JObject.DeepClone(x)`, `JObject.Properties(x)`.
- **Parse JSON with `JObject.Parse`.** `JsonConvert.DeserializeObject[Dictionary[str, str]](text)` fails in IronPython: more than one overload matches.
- **`installed` can be `True` or `'true'`.** Both work. Return `reasons` as a list.

## What the Marketplace app does for you

- Reads the zip in memory and gives you the item's text. Item files must be text (UTF-8).
- Works out add, update or unchanged from Check and a SHA-256 checksum.
- Records every item it installed, with your `localRef`. Uninstall gets it back.
- Never replaces an item unless the user picked **Replace** for it.
- Keeps items another installed package also installed. They never reach your Uninstall.
- Installs types in registry `order`, lowest first. Uninstalls in reverse.
- Skips your type on accounts that do not have your app.

## Example

The core handlers are the reference: `ivivaweb/SystemApps/Marketplace/5.0/PyScripts/Handlers.py`. A one-file type looks like this:

```python
# PyScripts/MarketplaceItems.py in your app. Account and ExecutionEnvironment are given to PyScripts services.
import ServiceDesk
xstr = ServiceDesk.Common.ConvertToString


def arg(args, key):
    return xstr(args[key]) if args.ContainsKey(key) else ''


def key_of(name):
    dtb = Account.DBService().ExecuteQuery('select [Key] from EquipmentTemplates where Name=@n', {'n': name})
    return xstr(dtb.Rows[0]['Key']) if dtb.Rows.Count > 0 else ''


# List: items for the builder
def EquipmentTemplateList(args):
    dtb = Account.DBService().ExecuteQuery('select Name id, Name title from EquipmentTemplates order by Name', {})
    return [{'id': xstr(r['id']), 'title': xstr(r['title'])} for r in dtb.Rows]


# Export: the same text the import takes
def EquipmentTemplateExport(args):
    res = Account.ExecuteService('IBMS.EquipmentTemplate:ExportAsText', {'Name': arg(args, 'itemId')}, ExecutionEnvironment)
    return {'file': xstr(res['data'])}


# Check: changes nothing
def EquipmentTemplateCheck(args):
    key = key_of(arg(args, 'itemId'))
    return {'installed': key != '', 'localRef': key, 'reasons': []}


# Install: create or replace
def EquipmentTemplateInstall(args):
    Account.ExecuteService('IBMS.EquipmentTemplate:ImportFromText', {'Definition': arg(args, 'definition')}, ExecutionEnvironment)
    return {'status': 'installed', 'localRef': key_of(arg(args, 'itemId'))}


# UninstallOptions: in use means keep only
def EquipmentTemplateUninstallOptions(args):
    used = Account.DBService().ExecuteQuery('select count(*) n from Equipment where TemplateKey=@k', {'k': arg(args, 'localRef')})
    if int(xstr(used.Rows[0]['n'])) > 0:
        return {'safe': False, 'usedBy': [{'type': 'link', 'id': '', 'title': 'Equipment'}], 'options': ['keep'], 'default': 'keep'}
    return {'safe': True, 'usedBy': [], 'options': ['remove', 'keep'], 'default': 'remove'}


# Uninstall: never delete data records
def EquipmentTemplateUninstall(args):
    if arg(args, 'option') != 'remove':
        return {'status': 'kept'}
    Account.ExecuteService('IBMS.EquipmentTemplate:Delete', {'Key': arg(args, 'localRef')}, ExecutionEnvironment)
    return {'status': 'removed'}
```

The table and service names above are made up. Use your app's own.

Declare them in your app's `Services.xml`:

```xml
<Service name='MarketplaceEquipmentTemplateList' type='python' function='MarketplaceItems.EquipmentTemplateList' />
<Service name='MarketplaceEquipmentTemplateExport' type='python' function='MarketplaceItems.EquipmentTemplateExport' />
<Service name='MarketplaceEquipmentTemplateCheck' type='python' function='MarketplaceItems.EquipmentTemplateCheck' />
<Service name='MarketplaceEquipmentTemplateInstall' type='python' function='MarketplaceItems.EquipmentTemplateInstall' />
<Service name='MarketplaceEquipmentTemplateUninstallOptions' type='python' function='MarketplaceItems.EquipmentTemplateUninstallOptions' />
<Service name='MarketplaceEquipmentTemplateUninstall' type='python' function='MarketplaceItems.EquipmentTemplateUninstall' />
```

## The registry

Core lists every type in `ivivaweb/SystemApps/Marketplace/5.0/ItemTypes.json`:

```json
{
  "type": "ibms.equipment-template",
  "app": "IBMS",
  "title": "Equipment template",
  "icon": "phl wrench",
  "order": 80,
  "uninstallOptions": ["remove", "keep"],
  "services": {
    "list": "IBMS.MarketplaceEquipmentTemplateList",
    "export": "IBMS.MarketplaceEquipmentTemplateExport",
    "check": "IBMS.MarketplaceEquipmentTemplateCheck",
    "install": "IBMS.MarketplaceEquipmentTemplateInstall",
    "uninstallOptions": "IBMS.MarketplaceEquipmentTemplateUninstallOptions",
    "uninstall": "IBMS.MarketplaceEquipmentTemplateUninstall"
  }
}
```

- `app`: the type is skipped on accounts without this app.
- `order`: install order. Lower first.
- `uninstallOptions`: every option your type can ever offer.
- A package names only the `type`. It never names a service.

## Add support for your type

1. Build the 6 services in your app, as above.
2. Test them on your account by calling each service. One way, as a user who may install:

   ```bash
   curl -s https://<your-site>/api/UXP/ExecuteBatch -H "Authorization: APIKEY <key>" \
     --form-string 'payload=[{"id":"1","app":"<App>","service":"MarketplaceEquipmentTemplateCheck","parameters":{"itemId":"<id>","options":"{}","definition":"<text>"}}]'
   ```

   The key is the `SecurityToken` from `POST /api/auth/login`. Then check:
   - List shows your items.
   - Export then Install on another account gives the same item.
   - Check gives `installed: false` on a clean account and `true` after Install.
   - UninstallOptions offers only `keep` while the item is in use.
3. Send the core team your service names (4 or 6), your `uninstallOptions` and the minimum version of your app.
4. Core adds them to `ItemTypes.json` in the next core release.
5. Test end to end: build a package with your item, install it on another account, uninstall it.

A new type that is not in the table above also needs adding to the marketplace's type list. Ask the core team.
