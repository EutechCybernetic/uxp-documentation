# Publishing

Publishing happens on the marketplace admin site. Your marketplace admin gives you the address and an account. The first sign-in asks you to set your own password. **Forgot password** sends a code by email.

## Developer

### Publish a version

1. Open **Publish package**.
2. Drop the package `.zip`.
3. The checks run. Errors are listed with the file they are in. Fix them and drop the zip again.
4. Read the summary: listing, items, needs and the live version.
5. Click **Submit for review**, then type the word shown. The version goes to the review queue.

Without submitting, the version stays a draft. Open it from the package and submit it later.

### Your packages

| Page | Shows |
|---|---|
| **All packages** | Every package. Packages you cannot change are read only. |
| **My packages** | Packages you own or were given access to. **Needs you** shows what waits for you, such as a rejected version. |

Open a package to see:

- **Overview:** the live version, set-up screen, needs and installs in the last 30 days.
- **Versions:** each version and its state. Open one to see its checks, changes and comments.
- **Access:** who can change it.

On a version:

- **Withdraw** takes a submitted version out of the queue.
- A rejected version shows the admin's reason. Fix it and upload the same version again.
- Comments are a thread with the reviewer.

### Publish keys

For publishing from CI with `lucy-xp`.

1. Open **Publish keys**.
2. Create a key with a name. The secret shows once. Copy it into your CI secret store.
3. Revoke a key when it is no longer needed.

Keys last up to 365 days. You can have up to 10 active keys. See [Marketplace CLI](cli.md).

## Admin

### Review

1. Open **Review queue**. It lists every submitted version.
2. Open one. Check the overview, items, needs, set-up screen, changes and check results. Warnings, such as text that looks like a key, need your judgement.
3. **Approve:** the version goes live at once. Accounts with an older version see an update.
4. **Reject:** give a reason. The publisher sees it and can publish the version again.

You type the word shown to confirm each one.

### Packages

| Action | Where | What it does |
|---|---|---|
| **Yank** | a version | Takes it out of the catalogue, with a reason. Accounts that have it keep it. The version number cannot be used again. |
| **Feature in iviva** | a package | Shows it in the Featured banner of the iviva Marketplace app. |
| **Access** | a package | Give a developer access to change it. The owner keeps access. |

### Users

**Users** lists everyone. **Add user** sends an invite by email.

- Role: **Developer** or **Admin**. Change it with **Make admin** or **Make developer**.
- **Disable** stops a user from signing in. **Enable** lets them back in.

### Lists

**Categories** has three tabs:

- **Categories:** business areas packages can pick.
- **Industries:** industries packages can pick.
- **Widget categories:** the groups of the dashboard widget drawer, and which categories fall in each.

### Audit log

Every change: uploads, reviews, access, keys, users and lists. Filter by day, action or package or user.
