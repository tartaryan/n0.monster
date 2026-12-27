# n0.monster

**Started on 27 December 2026.**

**Build a clone of your messenger before they cut you off.**

A private messenger for your family, on a server you own. From 1 January 2027, one command on a Linux machine sets it up, and the people you invite can write, talk and send mail to each other.

[Manifest](./MANIFEST.md): why. [Mission](./MISSION.md): what it gives you. [Roadmap](./ROADMAP.md): what comes next.

## Where we are

As of 27 December 2026:

| | |
|---|---|
| **Here today** | The idea, the mission, the roadmap and the docs, open to read. There is nothing to install yet. |
| **Built, in testing before the first release** | Private chat with files. Group chat. Push-to-talk that also leaves a recording. Mail between people on the same server. Word search in the chats you have opened on your device. |
| **Being built** | M0M, one place for your recordings, your files and a search through all of it. Skins. The new frame from the [Mission](./MISSION.md). |
| **Coming** | A desktop app, your own server from 1 January 2027, and more in the [Roadmap](./ROADMAP.md). |

The installer and the server configuration will be added here. The app itself will come as a ready, signed package, attached to each release. Its source code is not in this repository.

## Three parts

| Part | What it does |
|---|---|
| TXT | Direct and group messages with files. |
| PTT | Push-to-talk: hold the button and speak. Every press is also saved as a recording in the chat, so a person who was away can play it later. |
| T@IL | Mail with an address on your own server. |

It is a messenger for people. Agents and MCP are disabled in this release; no model keys are shipped.

## Install

> **Self-hosting opens on 1 January 2027.** The download below is not available before that day.

You need a server with Ubuntu 24.04, root access and a public IPv4 address. 4 GB of RAM is the right size, with one CPU core for a few people or two for more, and 10 GB of free disk or more. A domain is optional: without one the installer gives you an automatic address with a certificate.

```bash
curl -fsSL https://github.com/tartaryan/n0.monster/releases/latest/download/install.sh | sudo env KLON_NAZWA="Our House" bash
```

`KLON_NAZWA` is the name your family will see. The installer checks the signature of the package before it unpacks anything, and stops if the signature is wrong. At the end it prints your address and a one-time Owner code. Open the address, enter the code, and invite the others.

Sign-up is closed by default: nobody can create an account on your server without an invitation code from you.

You will be able to read the script first: download it, open it, then run it.

```bash
curl -fsSL https://github.com/tartaryan/n0.monster/releases/latest/download/install.sh -o install.sh
sudo env KLON_NAZWA="Our House" bash install.sh
```

To check a release yourself before you run it, see [Check a release by hand](./SELF-HOST.md#check-a-release-by-hand).

Ports, domains, every `klon` command, backups, updates and what to do when something fails: [SELF-HOST.md](./SELF-HOST.md).

## Who can read what

This is how the first release will work:

- Written messages, files and saved recordings between two people are end-to-end encrypted.
- One exception: a text to someone who has not opened the app yet. Their keys do not exist, so your server can read it. Files and recordings are not sent until the keys are there.
- Notes you write to yourself are readable by the server.
- Group channels and mail are readable by the server. The server is yours.
- Live push-to-talk between two people starts only after both apps confirm a shared key, and is then end-to-end encrypted. Until then, your press is sent as an encrypted recording.
- Live push-to-talk in a group channel is not end-to-end encrypted: your server can hear it.

## What this release does not promise

We say it plainly, so you know what to expect:

- **Your old chats.** N0 starts empty. It does not copy messages or contacts from another app.
- **Mail to the whole world.** Mail between people on your server works. To write to outside addresses you need your own domain, its DNS records and an open port 25. Many providers block that port.
- **Notifications in the Android app.** The Android app from your server has no push yet. Notifications work in the browser and in the web app added to the home screen.
- **A separate voicemail queue.** A push-to-talk recording waits in the chat where it was sent. There is no separate list of missed recordings.
- **A server with no public address.** The installer needs one. A Raspberry Pi is not tested yet.
- **An iPhone app in the App Store.** On an iPhone, people use the web app.
- **Getting back in without the 12 backup words.** If both the passphrase and the words are lost, nobody can restore the account, including the person who runs the server.
- **Automatic backups.** There is a backup command. You run it, or put it on a schedule yourself.

## What is in this repository

| File | What it is |
|---|---|
| [MANIFEST.md](./MANIFEST.md) | why we build it |
| [MISSION.md](./MISSION.md) | what it gives you, field by field |
| [ROADMAP.md](./ROADMAP.md) | the next blocks, with dates where they are set |
| [SELF-HOST.md](./SELF-HOST.md) | the guide to running your own server, for the first release |
| [CHANGELOG.md](./CHANGELOG.md) | what changed and when |

## Licenses

There are two, and they are different:

- **The docs** in this repository, and the installer and the configuration when they are added: MIT. See [LICENSE](./LICENSE).
- **The app package** in the releases: Business Source License 1.1. You can run it for your family on your own server. You may not offer it to other people as a hosted or managed service. The full text will be inside the package.

Changes: [CHANGELOG.md](./CHANGELOG.md). Security reports: [SECURITY.md](./SECURITY.md).
