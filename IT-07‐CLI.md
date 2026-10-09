# Guida alla CLI

La CLI è l'interfaccia adatta per scripting, automazione e operazioni amministrative.

## Comandi principali

    keys-ng version
    keys-ng keys
    keys-ng keys --secret
    keys-ng init VAULT --recipient FINGERPRINT --signer FINGERPRINT
    keys-ng list VAULT
    keys-ng search VAULT TERM
    keys-ng show VAULT ENTRY_ID
    keys-ng add VAULT --title Titolo --username utente
    keys-ng edit VAULT ENTRY_ID --title NuovoTitolo
    keys-ng delete VAULT ENTRY_ID

Le impronte OpenPGP devono essere complete. keys-ng keys --secret mostra le chiavi private disponibili per la firma.

## Password, TOTP e azioni

    keys-ng password VAULT ENTRY_ID
    keys-ng password VAULT ENTRY_ID --copy
    keys-ng otp VAULT ENTRY_ID --copy
    keys-ng otp VAULT ENTRY_ID --watch
    keys-ng open VAULT ENTRY_ID
    keys-ng generate --length 24

Per SSH:

    keys-ng add VAULT --title "Server via bastion" --username mario --ssh-host server.internal --ssh-port 22 --ssh-options '-J bastion.example.org -o ServerAliveInterval=30'

Le opzioni SSH vengono convertite in argomenti e non vengono eseguite da una shell.

## Cartelle

    keys-ng folder list VAULT
    keys-ng folder create VAULT 'Personal/Cloud'
    keys-ng folder rename VAULT FOLDER_ID Nome
    keys-ng folder move VAULT FOLDER_ID '/'
    keys-ng folder delete VAULT FOLDER_ID
    keys-ng move VAULT ENTRY_ID 'Personal/Cloud'

## Import ed export

    keys-ng import-keepassxc DATABASE.kdbx VAULT
    keys-ng import-keepassxc export.xml VAULT --format xml
    keys-ng export-entry VAULT ENTRY_ID entry.xml
    keys-ng export-vault VAULT vault.xml
    keys-ng migrate-legacy OLD_KEYROOT VAULT --verify

Per l'inbox e le voci standalone vedere Inbox.md.

## Impostazioni e lingua

    keys-ng --language it list VAULT
    keys-ng doctor

Le impostazioni globali sono in un file TOML gestito da platformdirs. La CLI usa le stesse impostazioni di clipboard, GnuPG e launcher delle altre interfacce.