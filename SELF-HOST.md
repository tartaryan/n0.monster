# Run your own N0 server

> Draft guide for the first release. The installer is not published yet, and details may still change before 1 January 2027.

From 1 January 2027, one command puts a private messenger for your family or crew on a Linux server you control: direct and group messages, mail,
files and push-to-talk, with your own name and colour. Messages between two people are end-to-end encrypted,
except a text to someone who has not opened the app yet and has no keys. Group
channels and mail are readable by the server, which is yours.

It is a messenger for people. Agents and MCP are disabled in this release; no model keys are shipped.

## What you need

| | |
|---|---|
| Server | Ubuntu 24.04, root access, a public IPv4 address. 4 GB of RAM is the right size. We measured about 1.7 GB with three people talking at once, so 2 GB is enough only for two or three people, and only with the 2 GB of swap the installer adds. Without swap, 2 GB runs out and the app stops answering. 10 GB of free disk or more. |
| CPU | One core is enough for the app with mail and live voice for a few people. Take two if more of you will talk at once: backups and updates then do not take time away from live voice. This is our estimate, we have not run a load test. |
| Open ports | The table below. |
| Domain | Optional. Without one you get `<your-ip>.sslip.io` with a certificate right away. With one, create the DNS A record **before** installing. |

| Port | What it is for |
|---|---|
| 80/tcp, 443/tcp | The app and its certificate. Without them nothing works. |
| 443/udp | The same app over HTTP/3. Optional. |
| 7881/tcp, 7882/udp | Live push-to-talk. When both are closed, the other person gets the recording instead. |
| 3478/tcp, 3478/udp | A helper for live push-to-talk: a phone asks it for its own address, and it can pass the sound on when a network blocks the two ports above. |
| 25/tcp | Mail from other providers. Not needed with `KLON_POCZTA=0`. |

Open them in your provider's firewall too: the installer opens them only in the server's own firewall. A second copy of the app on the same
server needs its own voice ports: run its installer with `KLON_PORT_GLOS_TCP` and `KLON_PORT_GLOS_UDP` set to free ports. Live voice in a group
is not end-to-end encrypted: the server relays it and can hear it.

A home box behind a router needs those ports forwarded to it. A machine with no public address is not supported yet.

## Install

> **Self-hosting opens on 1 January 2027.** The download below is not available before that day.

```bash
curl -fsSL https://github.com/tartaryan/n0.monster/releases/latest/download/install.sh | sudo env KLON_NAZWA="Our House" bash
```

Optional settings, in the same place as `KLON_NAZWA`:

| Variable | What it does |
|---|---|
| `KLON_DOMENA=chat.example.com` | your own domain. Choose it before anyone joins: it cannot change once there are accounts (see below) |
| `KLON_ACME_EMAIL=you@example.com` | address for certificate notices |
| `KLON_TRYB=otwarty` | open sign-up (the default, `zamkniety`, is invite only) |
| `KLON_KOLOR=#3366ff` | accent colour |
| `KLON_DOMENA_POCZTY=example.org` | mail addresses in another domain than the app (`name@example.org`, with the app at `KLON_DOMENA`). Point its A record at this server too, and set the server's reverse DNS name to it |
| `KLON_POCZTA=0` | no mail server |

The installer checks the name, the domain and ports 80/443 first, then installs Docker, downloads the package (about 13 MB,
checked against its SHA-256) and the container images, loads the database and starts everything. The first time, allow about 10 minutes: most of it is downloading the container images. Later runs take 2 to 4 minutes. Running it again is safe: it keeps
your data and secrets.

To read the script before running it: `curl -fsSL https://github.com/tartaryan/n0.monster/releases/latest/download/install.sh -o install.sh`, read, then
`sudo env KLON_NAZWA="Our House" bash install.sh`.

### The domain stays

The password that signs a person in is made on their device from the passphrase or recovery words **and the domain of your server**. It keeps the
operator of one server from signing in as the same person on another. It also means that on a new domain nobody could sign in to their old account.
So once your server has accounts, the installer refuses another `KLON_DOMENA` and changes nothing. Without `KLON_DOMENA` the server gets an
automatic `sslip.io` address made from its IP address: fine for a trial, but it is lost with that IP address. For a server you want to keep, set
your own domain in the first install. `KLON_ZMIEN_DOMENE=1` changes the domain anyway and locks the existing accounts out.

### Check a release by hand

The installer does this check on its own. To do it yourself first, in an empty folder:

```bash
R=https://github.com/tartaryan/n0.monster/releases/latest/download
for f in install.sh klon-pakiet.tar.gz wydanie.json wydanie.json.sig; do curl -fsSLO "$R/$f"; done

# 1. the public release key, from the KLUCZ_WYDAN line of install.sh
{ echo "-----BEGIN PUBLIC KEY-----"; sed -n 's/^KLUCZ_WYDAN="\([^ "]*\).*/\1/p' install.sh | fold -w 64; echo "-----END PUBLIC KEY-----"; } > release-key.pem

# 2. the signature of the release description; the answer must be: Verified OK
openssl dgst -sha256 -verify release-key.pem -signature wydanie.json.sig wydanie.json

# 3. the SHA-256 of the package, as signed; the answer must be: klon-pakiet.tar.gz: OK
python3 -c 'import json; print(json.load(open("wydanie.json"))["pakiet_sha256"] + "  klon-pakiet.tar.gz")' | sha256sum -c -
```

Then install exactly these files: `sudo env KLON_NAZWA="Our House" bash install.sh` takes the package that lies next to it.

What this does not prove: the key comes from the same page as the package. It shows that the files belong together and were not damaged
on the way. Keep `release-key.pem` from your first install. Later releases pass with the same key, and your server
checks that at every update. If the key ever has to change, the new one first comes in a release signed with the old one.

## First administrator

At the end the installer prints your address and a one-time **Owner code**. Open `https://<your-address>/klon/start`, enter the code,
choose your name and a passphrase. The first person to use the code owns the app. The code is valid for 7 days; before anyone has
claimed the app, `sudo klon owner-code` prints a new one and cancels the old one. Invite others from the app, or with `sudo klon invite-code`.

Sign-up is closed: without an invitation code nobody can create an account. `KLON_TRYB=otwarty` opens it to everyone who knows the address.

The Owner code is shown on the screen and kept in `/etc/klon/wynik.json`, which only root can read. It is not written to
`/var/log/klon-install.log`. If you install with cloud-init, its own log (`/var/log/cloud-init-output.log`) keeps everything the screen showed,
the code too. A used code opens nothing.

The app then shows **12 backup words**. Write them down on paper: with a lost phone or a forgotten passphrase they are the only way
back to the account. There is no "forgot password" mail, and a new invite code makes a new, empty account.

## Notifications

The browser and the installed web app can notify you about new messages and voice notes: turn it on in the app's notification
settings (on an iPhone add the app to the Home Screen first). The Android app package from your server has no push yet, because it
has no Firebase. A notification from a chat between two people carries no message text; one from a group shows the start of the
message unless you turn on "Hide message text in notifications". It travels encrypted through the push service of your browser's maker.

## Mail

Mail is built in and needs no key or account from you. You read it in the app (there is no IMAP or SMTP login).
Mail between family servers works right away, over HTTPS. For the rest of the world you need your own domain:
`sudo klon poczta` shows one list of DNS records to add (MX, SPF, DKIM, DMARC, MTA-STS), marks what is already
there, or says there is nothing to do. If your provider blocks outgoing port 25, or the reverse DNS name of the
server is not your domain, mail to the outside world does not go out, unless you name a relay of your own in
`KLON_PRZEKAZNIK`; mail between family servers still works. Mail that can't
go out waits up to 48 hours and is then marked as failed. In the app, "sent" means your
server took the message, not that it was delivered. With an
automatic `sslip.io` address, mail does not go out to the outside world.

## Back up and restore

```bash
sudo klon backup                      # written to /var/backups/klon/
sudo klon backup /mnt/usb/house.tar.gz
```

The services stop while the file is written, about half a minute for a new family, and start again after it. The file holds the database, uploaded files, mail, settings and
secrets. It is not encrypted: keep it private, and keep a copy **somewhere else than this server**. Backups are not scheduled for
you. For a nightly one, add to root's crontab: `17 3 * * * /usr/local/bin/klon backup`, and delete old files yourself.

Restore on a new server:

1. Run the installer there with any name.
2. Copy the backup file over and run `sudo klon restore house.tar.gz --yes`. This replaces everything on that server.
   Accounts, messages, name and settings come back as they were on the day of the backup.
3. Point your domain at the new address. An automatic `sslip.io` address changes with the server, and accounts made on the old one cannot
   sign in on the new one: people have to join again.
4. If the backup is older than the installed app, run the installer once more, this time without `KLON_NAZWA` or any other setting:
   `curl -fsSL https://github.com/tartaryan/n0.monster/releases/latest/download/install.sh | sudo bash`. It updates the database and keeps the restored name,
   colour and mark. A name given here would replace the restored one.

## Updates

The server checks every 6 hours for a new release at the address it was installed from. Security patches install on their own. New
features install on their own unless you choose otherwise: `sudo klon aktualizacje zapytaj` (ask me) or `wstrzymaj` (hold).
Before an update it saves the code, settings and database. The app is away for a minute or two while it updates. If the new version does
not come up, the server goes back by itself to the old code and the saved database; that takes about 7 minutes. `sudo klon cofnij` goes
back to the previous code by hand and leaves the data as it is. Updates do not remove your data.

Know what you are trusting: the server runs release packages from that address as root. Every release is signed. The installer and the
updater check the signature against the key they came with, then the SHA-256 of the package, and refuse a release that fails either
check. Both also refuse a release older than the one you have. To install from your own copy of our releases, set
`KLON_PAKIET_URL`. A package you change yourself needs your own signing key, built into your own installer.

To stop your own server from asking for new versions at all: `sudo klon aktualizacje wylacz` (turn it back on with `wlacz`).
Security patches stop too, so run `sudo klon aktualizuj` by hand now and then.

## All `klon` commands

Run them on the server, with `sudo`. A name after a slash means the same command.

| Command | What it does |
|---|---|
| `sudo klon status` | state of the services, the outbound firewall and live voice |
| `sudo klon logs [service]` / `logi` | the last 100 lines of the logs |
| `sudo klon owner-code` / `kod-ownera` | a new Owner code; the old one stops working. Only until someone has claimed the app |
| `sudo klon invite-code` / `kod-zaproszenia` | an invitation code for one new member, valid for 7 days |
| `sudo klon backup [file]` / `kopia` | the whole server in one file; the services stop for a moment |
| `sudo klon restore <file> --yes` / `odtworz` | replaces everything on this server with that backup |
| `sudo klon aktualizuj` | installs the newest version now, and goes back by itself if it fails |
| `sudo klon aktualizacje [stan]` | the result of the last update check |
| `sudo klon aktualizacje auto`, `zapytaj`, `wstrzymaj` | new features: install on their own, ask me first, hold |
| `sudo klon aktualizacje zgoda` | approves the version that is waiting for you |
| `sudo klon aktualizacje wylacz`, `wlacz` | stops asking for new versions at all, security patches too; asks again |
| `sudo klon cofnij` | back to the previous version of the code; the data stays |
| `sudo klon poczta` | sets up mail again and shows the DNS records to add |
| `sudo klon marka` | applies the name, colour and mark again |
| `sudo klon wyjscia` / `outbound` | where the server may connect, and the last refused connections |
| `sudo klon wyjscia powiadomienia on`, `off` | browser notifications; in the same way `przekaznik` (your mail relay) and `sasiedzi` (mail straight to other servers of this network) |
| `sudo klon glos-w-sieci on [address]`, `off` / `voice-network` | voice through your private network |
| `sudo klon network invite <name>` / `siec` | links two family servers: prints a one-time code for the other one, valid for 7 days |
| `sudo klon network join <code>`, `status`, `remove <name>` | joins with that code, shows the linked servers, unlinks one |
| `sudo klon czujka` | checks the server's own files, SSH logins and outgoing connections now; a timer does it every minute |
| `sudo klon czujka-wzorzec` | run it after you change the server's files on purpose, otherwise the Owner gets an alarm |
| `sudo klon error-reports` / `zgloszenia` | says that this release never sends error reports |
| `sudo klon help` | a short list of commands |

## Voice inside your private network

Off by default. If your server and your phones share a private network (Tailscale, for example), push-to-talk can travel
through that network instead of the public internet:

```bash
sudo klon glos-w-sieci on        # finds the server's address in the private network; or: on 100.101.102.103
sudo klon glos-w-sieci off
```

A phone inside the network then sends sound to the server's private address; a phone outside it works as before. Sound still
passes through your server and is encrypted the same way. For this to work with no internet at all, your domain name must also
point to the server's private address inside that network (in Tailscale: a split DNS entry for your domain).

## What your server connects to

The containers have no way out to the internet, except for this list:

| What | Where | Turn it off |
|---|---|---|
| Certificate for your address | Let's Encrypt | no |
| Notifications when the app is closed in a browser | the push service of that browser (Google, Mozilla, Apple or Microsoft). The text is encrypted, they only see that something arrived | `sudo klon wyjscia powiadomienia off` |
| Mail to the world | other mail servers, port 25 | install without mail |
| Mail relay | none, unless you set one with `KLON_PRZEKAZNIK` (it must answer on https, port 443). Used only when this server cannot send mail to the world itself | `sudo klon wyjscia przekaznik off` |
| Mail straight to other servers of this network | only a domain that answers with a mail card at `/.well-known/m0-poczta`. To find out, the server asks that address once for each new domain you write to | `sudo klon wyjscia sasiedzi off` (such mail then goes as ordinary mail) |
| Voice | the phones in the conversation | – |

The server itself also contacts Ubuntu and Docker Hub during install and updates, and GitHub for new versions.
`sudo klon wyjscia` shows the rules and the last refused connections.

## When something fails

| What you see | What to do |
|---|---|
| `SETUP: port 80 is already in use` | stop the other web server, or put this app behind your Caddy with `KLON_ZA_PROXY=<docker network>` |
| `SETUP: ... does not resolve yet` | add the DNS A record, wait, run again |
| `SETUP: https://... does not answer` | open ports 80 and 443 at your provider, then run again |
| live voice does not connect, the button stays on `CONNECTING…` or `RECONNECTING` | open 7881/tcp and 7882/udp in your provider's firewall. The installer opens them only in the server's own firewall (ufw). `sudo klon status` says whether the voice server runs; `sudo bash /opt/klon/proba-glosu.sh` tests the sound from the inside |
| anything else | the log is `/var/log/klon-install.log`; `sudo klon status`, `sudo klon logs <service>` |

## What is not there yet

- No iPhone app in the App Store. On an iPhone people use the web app, added to the Home Screen.
- No way back to an account when both the passphrase and the 12 words are gone. The administrator cannot restore it.
- No scheduled backups, and no console for running many families at once.

## Remove

`cd /opt/klon && sudo docker compose --env-file .env down` stops the app and keeps the data. Add `-v` to delete the data too: that
cannot be undone. The timers are named `klon-*` (`systemctl list-timers 'klon-*'`).
