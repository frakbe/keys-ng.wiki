# Keys NG

Keys NG is a cross-platform OpenPGP password manager, rewritten in Python from the original Keys project.

## Goals

The project aims to provide:

- credentials encrypted at rest with GnuPG/OpenPGP;
- one independent encrypted file for each entry;
- fast search through an encrypted catalog;
- encrypted logical folders without exposing folder names in the filesystem;
- a common data model shared by the CLI, TUI and GUI;
- passwords, usernames, notes, TOTP, URLs, SSH and RDP in the same entry;
- controlled sharing of individual entries through the inbox and public keys;
- interoperability with KeePassXC import and export;
- safe migration from legacy Keys vaults.

Keys NG delegates cryptographic operations to GnuPG and does not handle private-key passphrases directly. During normal operation it avoids creating plaintext temporary files, but an unlocked vault remains exposed to the operating system, clipboard, GnuPG process and external SSH/RDP programs.

## Main features

- multiple vaults in the GUI;
- encrypted catalog and folder structure;
- entry signing and signature verification;
- {REF:U@I:UUID} and {REF:P@I:UUID} references;
- password generation using secrets;
- RFC 6238 TOTP, otpauth:// URIs and optional QR import;
- URL, SSH, RDP and command actions using shell=False;
- clipboard timeout and automatic locking;
- desktop integration for Linux, Windows and macOS;
- Python wheel, GNU/Linux Flatpak and Windows MSI packages.

## Wiki pages

- GNU/Linux installation: Installation-Linux.md
- Windows installation: Installation-Windows.md
- macOS installation: Installation-macOS.md
- Building from source: Build-from-source.md
- CLI guide: CLI.md
- TUI guide: TUI.md
- GUI guide: GUI.md
- Inbox and standalone entries: Inbox.md
- KeePassXC import and export: KeePassXC.md
- Migration from legacy Keys: Legacy.md
- Advanced vault management: Advanced-Vault-Management.md

## Project status

Keys NG is under development. Before using it as your only password store, keep verified backups and review the security documentation included in the repository.
