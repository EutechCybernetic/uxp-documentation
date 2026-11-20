# Second Test Build: User Dashboard, Email Template Issues, Media Picker

Changes added to 5.2.0 after the first test build. Everything else on the [v5.2.0](README.md) page still applies.

- **Tickets:** [LPVR-1352](https://eutech.atlassian.net/browse/LPVR-1352), [LPVR-1382](https://eutech.atlassian.net/browse/LPVR-1382). The User dashboard came in as a merge request with no ticket.
- **Needs:** core 5.2.0 and uxp 5.2.0. The User dashboard also needs the iviva.dx 5.2.0 dashboard widget bundle.

# User Dashboard

- **New landing page:** the User app opens on a **Dashboard**. It was the Users list.
- **Menu:** a new **Dashboard** link in the User app.
- **Access:** the same as the Users page (`User:cansearchusers`). Users without it don't see the link.
- **Widgets:**
  - **User overview:** tiles for users, active, never signed in, login disabled, failed sign-ins, admin rights, user groups, recently added and data health.
  - **User explorer:** users grouped by group, site or type. Click to drill in.
  - **Sign-in activity:** last sign-in spread, users added per month and failed sign-in attempts.
  - **User directory:** search by name, login or email. **Export CSV**.
  - **Groups and roles:** each group with its app and user counts.
  - **Data health:** which user fields are missing.
- **Layout:** admins can rearrange the dashboard. Phones and user groups can have their own layout.
- **Widgets come from iviva.dx:** without the dashboard widget bundle, each widget shows "Unable to find the view".

# Email Template Issues

- **Full HTML kept:** an email body with an unmatched `{{` or `}}` lost most of its content and styles on save. The code view showed cut-off HTML. Now the full HTML is always kept, and the code view matches the canvas.
- **Text:** emoji and non-Latin text no longer turn into `?`.
- **Issues panel:** a new button in the editor toolbar, with a count. It lists:
  - unmatched `{{ }}`;
  - a placeholder missing its `}`;
  - elements mail clients remove;
  - images with a local address.
- **Markers:** on the canvas the problem elements are outlined. In the code view the problem text is underlined, with the message on hover.
- **Jump to the problem:** clicking an issue selects the element on the canvas, or the exact text in the code view. The panel stays open in the code view.
- **After import:** the panel opens by itself when the imported template has problems.
- **Save:** while any issue is listed, Save shows "The body has issues" and saves nothing. Closing the alert opens the Issues panel and scrolls to the editor.
- **Code editor (uxp):** `CodeEditor` takes an optional `markers` list. Each marker underlines a part of the code with a message on hover. A new `revealRange` ref method selects a part of the code and scrolls to it. Editors that don't pass markers are unchanged.

# Media Picker Size Limit

- **0 MB means no limit:** with chunked upload on, the picker showed "Up to 0 MB" and refused every image: "This file is 1.1 MB. The limit is 0 MB." It also refused images picked from My Media. Now the picker shows no size chip and accepts the file.
- **With a limit set:** the picker still shows "Up to N MB" and refuses larger files. A large image picked from My Media offers **Crop and resize**.

# Testing Focus

- **User dashboard:**
  - Open the User app as an admin. It lands on **Dashboard**, and all six widgets show data.
  - Open it as a user without `User:cansearchusers`. There is no Dashboard link.
  - Users, User Groups, a user's details, My Profile and My Media still work.
- **Email templates:**
  - In **Administration > Notifications > Custom Notification Templates**, import an HTML template with `alt="{{appName}"` and an emoji.
  - Check the Issues count and the outlines on the canvas.
  - Click Save and check the alert.
  - Step through the issues on the canvas and in the code view. Fix them, save and reopen. The full HTML and the emoji are kept.
  - JavaScript code editors elsewhere still show their own error underlines.
- **Media picker:**
  - Use the profile picture picker in **My Profile**.
  - Test with chunked upload on (`LargeUploadFileSizeMB` above 0) and off.
  - Try a file from the device, the **Upload** tab and **My Media**, both under and over `MaxUploadFileSizeMB`.
