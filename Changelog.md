# What's new

What changed in each version of PrivateGlue, newest first. To get a newer version, see [Updating](Updating).

## v0.10.2 (2026-12-19)

### Security
- **Docker image ships the latest Debian security fixes.** The image now installs Debian's
  security updates when it is built, so a release no longer waits for the Python base image
  to be rebuilt. The first image with this change includes the December 2026 OpenSSL and
  glibc fixes (Debian DSA-6682-1 and DSA-6693-1).

### Good to know when updating
- Nothing to do by hand. Docker: `docker compose pull` and `docker compose up -d`. Proxmox
  VE script: run `update` in the container. Your data, settings and backups stay as they are.

## v0.10.1 (2026-12-14)

### Added
- **Settings for a ready-made first start.** `PG_TWO_FACTOR_MIN=admins` makes two-factor
  sign-in required for every admin and keeps it that way. `PG_BASE_URL` fills in the address
  of your PrivateGlue for links in notifications. The `PG_MAIL_RELAY` settings set up the
  email channel through a mail relay on the same private network. All are off unless you set
  them. See Configuration in the user guide.
- **Restore a backup in a running install.** Under System & backups, click Restore next to a
  backup or upload a zip. PrivateGlue checks the backup first (its encryption key must open
  its stored passwords), shows what it holds and asks for your password before it replaces
  anything. It keeps a copy of the current state as a `before-restore` backup, then restarts
  and signs everyone out. Backups from a hosted PrivateGlue instance restore the same way.
- **Optional cap on accounts.** The new setting `PG_MAX_USERS` limits how many accounts an
  install may have, read-only ones included. Under Users you see "3 of 5 users", and Add user
  goes away at the limit. Nobody loses access when there are already more accounts. Not set
  means no limit, as before.

### Good to know when updating
- Nothing to do by hand.
- Restoring now accepts backups up to 2048 MB (it was 5 MB on the setup screen). The limit is
  the new optional setting `PG_RESTORE_MAX_MB`. Requests may now take up to 5 minutes before
  the server gives up, so a large upload is not cut off.

### Documentation
- **New guide page: Install on DigitalOcean.** From an empty account to PrivateGlue on a droplet
  with a cloud firewall, SSH key sign-in with root and password login switched off, HTTPS through
  Caddy, a note on blocked mail ports and backups.

### Fixed
- **`NOTIFICATION_TARGETS=public` can no longer be tricked by a changing DNS answer.** It used
  to check a webhook, ntfy or mail server name and then connect, which looked the name up a
  second time. A name that answered with a public address first and an internal one next got
  through. Now the address each connection actually reaches is checked too, and the
  connection is closed before anything is sent if it is internal. With this setting,
  notifications no longer go through `HTTP_PROXY`/`HTTPS_PROXY`.
- **The setup screen restores the newest backup** in the backups folder, not a random one.

## v0.10.0 (2026-12-14)

### Added
- **Ready for hundreds of clients.** With a tag or location per client, pages no longer list
  them all. The credential form suggests twelve tags and finds the others as you type, the
  credential list shows the ten most used tags with a **Find a tag** box for the rest, and
  the device list filters on location with a type-to-find box once there are more than 50.
  Search results open with links to each group. Big numbers get separators (15,162).
- **Notes with hundreds of clients.** The notes list shows the twelve most used tags with a
  **Find a tag** box for the rest, pages folder rows together with the notes and keeps the
  folder tree to twelve subfolders per level ("643 more folders"). The search box above the
  list also finds folder names and linked device names, and the device dropdown makes way
  for that search once more than 50 devices have notes. Each row shows one tag and how many
  more. The note editor suggests twelve tags, the ones used in the same folder first, and
  finds the others as you type.
- **Lists fit on a phone.** Device and credential rows stay on one line, the credential's
  username moves under its title and the tag filter scrolls sideways instead of filling the
  screen.
- **Folders for notes.** Keep notes apart per client, site or topic: `Clients/Acme`,
  `Homelab/Network`, up to four levels deep. Pick or type a folder when you write a note,
  change it to move the note, and browse folders in the list next to the notes. Notes can now
  be renamed too, and two notes in different folders can share a title. Folders are real
  folders in `./notes`. Links, attachments and the activity log follow a note when it moves.
- **A tidier notes list.** Notes show as compact rows instead of cards. A folder opens like
  a file browser, with its subfolders on top, and a folder can be renamed or moved with
  everything in it. On a phone a note's text now comes before its attachments.
- **GitHub notes sync keeps folders.** Push and pull now include notes in folders, in the
  same folders on both sides. A note you move or rename is moved on the other side at the
  next sync, as long as the old copy there was not changed in the meantime.
- **Notifications.** PrivateGlue can send a message by email, ntfy or webhook when a date to
  watch runs out (30, 7 and 1 day before, and on the day) or a password becomes due. Choose
  one daily summary or one message per item for each channel. Optional alerts for repeated
  failed sign-ins, a new administrator and two-factor sign-in being turned off. Set it up
  under Administration, Notifications. A message never contains a password or code.
- **Access for AI agents (MCP).** AI tools can look things up in PrivateGlue: devices, notes,
  dates to watch, and the credentials someone shared with them by ticking "AI agents may read
  this". Credentials that are not shared are invisible to agents. Read-only, with a personal
  token from your profile page, and off until an administrator turns it on. A shared
  credential's secret is only readable when an administrator allows it.
  Every call is in the activity log.

### Good to know when updating
- Nothing to do by hand. Notifications and AI agent access are off until you turn them on.
- New optional settings for a server you share with others: `NOTIFICATION_TARGETS`, `MCP` and
  `MCP_SECRETS`. See the Configuration page of the guide.
- On the first start, PrivateGlue links attachments and activity of notes to each note's
  fixed id instead of its file name. It makes a backup first, named
  `backup-<date>-before-note-folders.zip` in your backups. Old links to notes still work.
- After this update, going back to an older version is not supported. An older version does
  not see notes in folders, and it loses track of every note's attachments and activity,
  because those now follow the note's id. If you must go back, start the older version on an
  empty install and restore `backup-<date>-before-note-folders.zip` there. Anything you
  changed after the update is not in that backup.
- The first GitHub notes push after this update sends every `.meta.json` file once, because
  each note now has its id in it.

### Fixed
- **Faster note pages with thousands of notes.** Opening the note editor or a new note
  looked through the whole notes folder up to four times per page; it now does it once.
  With 2,000 notes the editor opens in 16 ms instead of 78 ms, and the notes list in 25 ms
  instead of 34 ms.
- **A note folder with a space in its name opens again.** A folder copied into `./notes` by
  hand, such as `Clients/Client 042`, showed in the folder list but opened empty.
- **The notes list loads fast with many notes.** It shows 50 notes at a time, last changed
  first or by name, and its search box now searches names, tags and text across all notes.
  Before, every note was opened and shown at once: with about 2,000 notes the page took
  half a second and grew to almost 2 MB. Notes changed outside PrivateGlue, by hand or by a
  GitHub pull, still show up straight away.
- **Long credential and device lists load fast.** Both lists now show 50 rows at a time
  (25, 100 or 200 if you prefer) and the search box searches the whole list on the server.
  Before, every row was sent at once: with thousands of credentials the page took many
  seconds and could time out. Device column sorting now sorts the whole list too.
  Filters on device, tag, type and location stay on while you page through.
- **Credential and note forms open fast with many devices.** The device box on these forms
  shows the linked devices and a search: with nothing typed it lists the first 50 devices
  by name, type to find others. Before, every device was put on the form, which made it
  several megabytes with thousands of devices. The device filter on the notes list now
  offers the devices that have notes.
- **Credential list, credential page, dashboard and search stay fast with thousands of
  items.** The credential list and page now read tags and password reminders only for the
  credentials on screen, and the dashboard counts devices and passwords to renew in the
  database instead of loading them all. Search shows the first 25 devices, credentials and
  notes with the total for each, and links to the full device and credential lists for the
  rest. Before, a short search term could build a page of several megabytes and take
  seconds.
- **Backups are a clean copy of the database, even while people are working.** The backup
  now copies the database with SQLite's own backup method instead of reading the file as
  it is. A backup made while someone saves a change can no longer catch it half written.
  The zip has the same layout as before, so older and newer backups restore the same way.
  During a backup the copy briefly needs as much free disk space as the database itself.
- **Scan from this server works when Docker runs in an unprivileged LXC.** On some hosts,
  such as Docker inside an unprivileged Proxmox container, ping was refused for the app and
  the scan found nothing. The image now gives ping the permission it needs itself.

### Changed
- **Every note gets a fixed id.** It is stored in the note's `.meta.json` file, so a note keeps
  its links, attachments and activity when you move or rename it.
- **Plainer wording in a few messages.** Sign-in, sign-up, CSV import and error messages
  say "sign in" throughout and drop filler. The error page now points to the server logs,
  which fits a Proxmox install as well as Docker. The demo banner no longer promises an
  hourly reset.

## v0.9.0 (2026-11-26)

### Fixed
- The "Roadmap" link under System & backups pointed to a page that was no longer kept up to
  date. It is replaced by links to the guide and to "What's new" on privateglue.app.

### Added
- **What's new** is now a page in the guide (privateglue.app/docs/changelog), with what each
  version brought.
- **Address on a credential.** Give a credential an address such as `https://10.0.10.11:8006`
  and open it in a new tab or copy it. It shows in the credential list, and a device gets
  "Open web interface" and "Copy SSH command" buttons.
- **One-time codes.** A credential can store the secret behind a two-factor login and shows
  the current six-digit code, ready to copy, so a shared login no longer depends on one
  person's phone.
- **Extra encrypted fields** on a credential, for an SSH private key, an API token or recovery
  codes. Each one is hidden until you show it and can be copied without showing it.
- **Password age and reminders.** A credential shows when its password was last changed. Ask
  for a reminder after 90 days, 180 days or a year; due passwords show on the dashboard and in
  the list. The previous five passwords are kept, encrypted, on the credential page.
- **Tags on credentials**, like the ones on notes, with a tag filter on the list.
- **Attachments.** Devices and notes can hold files such as a config export, a warranty PDF or
  a rack photo: 20 files of up to 5 MB each, included in backups.
- **Dates to watch.** Record warranty, support, licence and certificate end dates on a device.
  "Running out soon" on the dashboard lists what has expired or ends within 60 days.
- **Activity log** for administrators: who signed in, opened a credential, showed or copied a
  password and changed what, with filters and a CSV export. Each credential shows its recent
  activity. Passwords are never written to the log.
- **Two-factor sign-in.** Turn it on in your profile: after your password you type a code from
  an authenticator app, with ten recovery codes for when your phone is not at hand.
  Administrators can require it for admins or for everyone, and reset it for someone who lost
  their phone.

### Changed
- When a credential cannot be saved, the form comes back with what you typed. Before, it came
  back empty.
- Uploading a file that is too large now gives a clear message for attachments.

### Good to know when updating
- On the first start, PrivateGlue links attachments and activity of notes to each note's
  fixed id instead of its file name. It makes a backup first, named
  `backup-<date>-before-note-folders.zip` in your backups. Old links to notes still work.
- After this update, going back to an older version is not supported. An older version does
  not see notes in folders, and it loses track of every note's attachments and activity,
  because those now follow the note's id. If you must go back, start the older version on an
  empty install and restore `backup-<date>-before-note-folders.zip` there. Anything you
  changed after the update is not in that backup.
- The GitHub notes sync does not sync notes in folders yet.
- Nothing to do by hand. New tables are created at start-up, and attachments are stored inside
  the existing data folder.
- The Docker image and the Proxmox install pick up one new library by themselves (`segno`, for
  the QR code of two-factor sign-in).

## v0.8.2 (2026-11-25)

### Fixed
- **UniFi: a filled-in username and password are now used.** In v0.8.1 they were ignored while
  "Sign in with" still said "API key", and the test answered "Fill in the API key". The settings
  page now also shows only the fields of the way you chose.

## v0.8.1 (2026-11-25)

### Added
- **UniFi: sign in with username and password.** The self-hosted UniFi Network Server cannot
  create API keys, so the integration could not be used with it. Choose "Username and password"
  under "Sign in with" and use a local, view-only account. Signing in with an API key keeps
  working as before.

## v0.8.0 (2026-11-24)

### Added
- Versions now follow one scheme, `vBIG.SMALL.FIX` (for example `v0.8.0`), so every release
  also gets its own Docker image tag. The four-part versions `v0.7.0.1` to `v0.7.0.3` were
  the last of their kind.
- **More names in a scan from the server.** Besides DNS, the scan now asks each device for
  its NetBIOS name (Windows, NAS, Samba) and its mDNS name (Apple, Linux, printers). Devices
  that showed as a bare IP address now often show with their name.
- The server itself now shows with its MAC address in the scan result.

## v0.7.0.3 (2026-11-24)

### Changed
- **Scanning from the server is now a switch in the app.** An administrator turns it on under
  Devices > Discovered, without editing `.env` or restarting. It is still off by default.
  `ALLOW_SERVER_SCAN=true` keeps working and keeps it on. New: `ALLOW_SERVER_SCAN=never`
  keeps it off and hides the switch, for a server you share with others.

### Changed
- The user guide is now also published at https://privateglue.app/docs, with search. It is
  built from the same pages as the wiki and follows every release.

## v0.7.0.2 (2026-11-14)

### Fixed
- **Restoring a backup now takes effect by itself.** The app reloads after a restore, so the
  restored accounts and stored passwords work straight away. Before, the old database and
  encryption key stayed in use until someone restarted the container, and the notice that
  asked for it was easy to miss. A "Backup restored" page shows while it reloads.

### Removed
- The unused `/admin/restore` address. It could replace the database of a running install
  with a backup file from the backups folder. Restoring is only offered on the setup screen
  of a new install.

## v0.7.0.1 (2026-11-14)

### Added
- **Install on Proxmox VE without Docker.** One command in the Proxmox shell creates an LXC
  container and installs PrivateGlue in it as a systemd service, built on the community-scripts
  engine. `update` inside the container moves to the newest release and keeps your data. See
  "Install on Proxmox VE" in the guide.
- `PRIVATEGLUE_HOME`: the folder that holds data, notes, backups and the encryption key, for
  installs without Docker. The default is `/app`, so Docker installs do not change.
- Every release now comes with `privateglue-<version>.tar.gz` on the public repo: the app
  without Docker files or tests, which is what the Proxmox script downloads.

### Security
- **Sign-up is closed after the first account.** `/register` only works on a new install to
  create the first admin. Before, anyone who could reach the login page could create a
  read-only account, and read-only accounts can read every stored password. Admins create
  accounts under Users.
- Changing a password (or an admin changing a user's role or password) signs out every other
  session of that user.
- "Must change password at next sign-in" is now enforced: the user can reach nothing else first.
- The last administrator can no longer delete their own account (that would reopen the setup
  wizard for the next visitor).
- Signing out and creating a backup need a button press (POST). A link or an image in a note
  can no longer trigger them.
- Pages send a Content-Security-Policy: only the app's own scripts run. External images in
  notes still load over https; plain http images no longer do.
- Pages are no longer stored in browser or proxy caches.
- Redirects after sign-in and after a "no permission" message only go to pages of this app.
- The username check no longer answers anonymous visitors.
- Extra login rate limit per username (20 attempts an hour), next to the existing limit per address.
- New `TRUSTED_PROXIES` setting so rate limits see real visitor addresses behind a reverse proxy.
- Probe results are reduced to the known device fields before they are kept.
- Proxmox fetch errors no longer show internal details on the page.

- Updated Flask, Markdown, bleach, cryptography and requests to versions without known
  vulnerabilities (21 known issues in the old versions).

### Added
- **A user guide.** Installing, configuration, updating, backup and restore, reverse proxy,
  users, devices, network scan, integrations, notes, credentials, security and
  troubleshooting. It is written in `documentation/wiki` and published to the wiki of
  privateglue-public on every release.
- **Scan from this server.** Administrators can scan a private network straight from
  PrivateGlue under Devices > Discovered, without the separate probe. The result lands in
  the same review list. It is off unless you set `ALLOW_SERVER_SCAN=true`, only accepts
  private ranges and at most 1024 addresses per scan, and can also find machines that do
  not answer ping by trying a few common ports.
- **`docker-compose.host.yml`**: runs PrivateGlue on the host network. The scan needs that
  to see MAC addresses. It uses the same folders and key volume, so you can switch an
  existing install by swapping the compose file.
- The image now contains `ping` and `ip` for the scan.

### Changed
- **Every way to add devices is now in plain sight.** The device list has an Import menu
  (CSV file, network probe, sync from another system), the Add device page shows the same
  options next to the form, and so do the empty device list and the dashboard's New menu.
- The Discovered devices page always explains the probe in three steps, with a download
  link, the address and (for administrators) the key. Before, it was an empty page until a
  probe had already run.
- Device list: click a column header to sort. Administrators can tick several devices and
  delete them in one go, which helps after an import brought in too much.
- A device that came from an integration shows "Synced from" with a link to its record in
  the other system.
- Integrations: each one has a setup guide that opens inside the app, and Test connection
  and Sync now sit next to the settings instead of below them, with the current state.
- The device page's "Integrations" panel (live Proxmox and SNMP details) is now called
  "Live details", so it is not confused with the Integrations page.
- System page: the probe key row points to where the key is managed.

### Fixed
- Network probe: discovered devices no longer come and go between page loads. The list was
  kept in memory by whichever worker received it; it is now stored in the data folder and
  shared by all workers, and survives a restart.
- Network probe: importing can no longer pick the wrong devices when the probe sends a new
  list while the review page is open.

### Changed
- Existing installs: one column is added to the user table automatically on start. Everyone
  stays signed in.

### Added
- Network probe set-up for administrators under Devices > Discovered: the address, the API
  key (hidden until shown, with a copy button) and a button to create a new key. Before, the
  key could only be read from a file in the data volume.
- "Clear list" on the discovered devices page, and the time the list was received.
- The probe API answers with a readable JSON error and only keeps entries with a valid IP address.
- Integrations (Administration > Integrations, admins only): a common home for modules that
  connect PrivateGlue to other systems. Per integration: settings, test connection, sync now,
  an optional automatic schedule and a run history. Tokens are stored encrypted. Everything
  is off until you turn it on. See `documentation/integrations/README.md`.
- First five integrations, all off until you turn them on. Each has its own page under
  `documentation/integrations/`:
  - **NetBox**: imports devices and, optionally, virtual machines from NetBox 3.7 to 4.x
    (read-only, v1 and v2 tokens, status, site and tag filters).
  - **Proxmox VE**: imports cluster nodes, virtual machines and containers with a read-only
    API token.
  - **UniFi Network**: imports UniFi gateways, switches and access points, and optionally
    connected clients, using an API key.
  - **Microsoft Intune**: imports managed devices (name, serial, MAC, OS, version, type)
    through Microsoft Graph with a read-only app registration.
  - **GitHub notes sync**: pushes your notes to a GitHub repository as backup and history,
    or pulls them from one. One direction per run, nothing is ever deleted.
- `INTEGRATIONS_SCHEDULER=off` turns off automatic syncs.

---

Older versions are in the [full changelog](https://github.com/marcmylemans/privateglue-public/blob/main/.source/documentation/CHANGELOG.md).
