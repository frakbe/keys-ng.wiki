# Keys NG

Keys NG è un password manager OpenPGP multipiattaforma, riscritto in Python a partire dall'idea del progetto [Keys](https://sf.net/projects/keys) originale.

## Finalità

Il progetto mira a fornire:

- credenziali cifrate a riposo con GnuPG/OpenPGP;
- un file cifrato indipendente per ogni voce;
- ricerca veloce tramite catalogo cifrato;
- cartelle logiche cifrate, senza esporre i nomi delle cartelle nel filesystem;
- utilizzo tramite CLI, TUI e GUI con un modello dati comune;
- password, username, note, TOTP, URL, SSH e RDP nella stessa voce;
- condivisione controllata di singole voci tramite inbox e chiavi pubbliche;
- importazione ed esportazione interoperabile con KeePassXC;
- migrazione sicura dai vault Keys legacy.

Keys NG delega le operazioni crittografiche a GnuPG e non gestisce direttamente le passphrase delle chiavi private. Durante l'uso normale evita la creazione di file temporanei in chiaro, ma un vault sbloccato resta esposto ai rischi del sistema operativo, della clipboard, del processo GnuPG e dei programmi esterni SSH/RDP.

## Caratteristiche principali

- vault multipli nella GUI;
- catalogo e struttura delle cartelle cifrati;
- firma e verifica delle voci;
- riferimenti {REF:U@I:UUID} e {REF:P@I:UUID};
- generazione di password con secrets;
- TOTP RFC 6238, URI otpauth:// e import QR opzionale;
- azioni URL, SSH, RDP e comandi con shell=False;
- timeout della clipboard e blocco automatico;
- integrazione desktop per Linux, Windows e macOS;
- pacchetto Python wheel, Flatpak per GNU/Linux e MSI per Windows.

## Pagine del Wiki

- Installazione GNU/Linux: Installation-Linux.md
- Installazione Windows: Installation-Windows.md
- Installazione macOS: Installation-macOS.md
- Compilazione da sorgenti: Build-from-source.md
- Guida alla CLI: CLI.md
- Guida alla TUI: TUI.md
- Guida alla GUI: GUI.md
- Inbox e voci standalone: Inbox.md
- KeePassXC: importazione ed esportazione: KeePassXC.md
- Migrazione da Keys legacy: Legacy.md
- Gestione avanzata del vault: Advanced-Vault-Management.md

## Stato del progetto

Keys NG è in sviluppo. Prima di usare il programma come unico archivio delle password, mantenere backup verificati e considerare la documentazione di sicurezza presente nella repository.