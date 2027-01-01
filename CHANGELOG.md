# Changelog

## 27 December 2026: the start

- The repository opens with the installer, the server configuration and the docs.
- [MANIFEST](./MANIFEST.md) (a draft), [MISSION](./MISSION.md) and [ROADMAP](./ROADMAP.md).
- There is no app package yet. It comes with vol.1.

## 1 January 2027: vol.1

The first release of n0.monster.

- The front page is the app itself: signed out, you see the same frame, both side drawers with sample data and the price of the module. Payments are not open yet.
- TXT: direct and group messages with files.
- PTT: push-to-talk, live and saved as a recording in the chat.
- T@IL: mail with an address on your own server.
- One command installs everything on Ubuntu 24.04. The package is signed, and the installer checks the signature before it unpacks anything.
- Backup and restore of the whole server in one file.
- Agents and MCP are disabled in this release; no model keys are shipped.

What this release does not promise is listed in the [README](./README.md#what-this-release-does-not-promise).

## 1 January 2027: N0 vol.1, fixes for families

- On a phone, a chat opens ready to type. Push-to-talk stays under the middle button.
- Earlier messages come back when you open a chat again or sign back in.
- Sign out is in Settings, and your account number with your phrase lets you back in afterwards.
- The new-device screen says in plain words what happens and how to approve it on your old device.
- New members are no longer added to everyone's contacts automatically: you choose who you talk to.

## 1 January 2027: N0 vol.1.1

- More of the app is translated, including German, Polish, French, Arabic, Hindi, Chinese, Japanese, Italian, Hebrew, Vietnamese and Filipino.
- Keys: passwords, tokens and keys kept encrypted on your device.
- The version has a name: the footer of the right drawer says vol.1.1.
- The sample people on the signed-out page no longer mention another product.
- When GitHub does not answer, the installer and the updater try three other download addresses. The signature check is the same everywhere.
- The install command shown after checkout is the N0 one.
- On a phone, both corners of the top bar can be tapped again: people on the left, your account and memory on the right.
- Holding a finger on the empty background no longer opens an old menu. New chats start from the bottom drawer.
- After an update, the browser always opens the new version. Before, it could keep the old page and show it without its look.
- On a wide screen the server name no longer sits under the top bar, and the filters stay in place.
- The screen shows only the ports that work in this version: INT3RCOM, USB and HDMI.
- When outgoing mail is off, the app says again that mail inside your server works as usual.
