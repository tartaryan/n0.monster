# Security

## Report a problem

If you find a security problem in this repository or in the app package, please tell us privately first.

Open a private report on GitHub: go to the **Security** tab of this repository and choose **Report a vulnerability**. Only the maintainers see it.

Please include:

- what you found and where (file, address or screen),
- the version of your server: `sudo cat /opt/klon/WERSJA`,
- how to reproduce it,
- what an attacker could do with it.

Do not put passphrases, backup words, Owner codes, keys or other people's messages in the report. If you need to show a key, show only its first characters.

## What happens next

We answer as soon as we can, fix the problem, and tell you when the fix is out. Please give us time to fix it before you publish anything.

## Scope

This covers this repository, and the installer, the server configuration and the app package once they are published. Your own server is run by you: we cannot see it, log in to it or restore an account on it.

## Check a release

Every release comes with `wydanie.json` (the version and the SHA-256 of the package) and `wydanie.json.sig` (its signature). The installer and the updater check both, and refuse a package that does not match or is older than the one you have. To do the same check yourself, see [Check a release by hand](./SELF-HOST.md#check-a-release-by-hand).
