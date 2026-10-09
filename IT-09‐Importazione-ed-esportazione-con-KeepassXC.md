# KeePassXC: importazione ed esportazione

## Importazione KDBX

Per un database nativo KDBX Keys NG usa keepassxc-cli export --format xml e legge l'XML tramite pipe. La crittografia KDBX e le richieste di password, key-file e YubiKey restano a KeePassXC.

    keys-ng import-keepassxc Passwords.kdbx VAULT
    keys-ng import-keepassxc Passwords.kdbx VAULT --key-file database.keyx
    keys-ng import-keepassxc Passwords.kdbx VAULT --yubikey 2:SERIAL
    keys-ng import-keepassxc Passwords.kdbx VAULT --dry-run

## Importazione XML

    keys-ng import-keepassxc Passwords.xml VAULT --format xml

Sono normalmente importati gruppi, username, password, URL, note, tags, TOTP e campi stringa personalizzati. I gruppi diventano cartelle logiche cifrate.

Le voci SSH, RDP e le voci con comandi arbitrari possono contenere opzioni che non hanno una rappresentazione sicura o univoca in Keys NG. Se una voce contiene un comando non rappresentabile, il comando viene aggiunto alla sezione Note senza cancellare le note esistenti. L'import report la marca come importata parzialmente e richiede una revisione manuale. Questo comportamento vale sia per KDBX sia per XML.

## Limiti noti

- gli allegati non vengono migrati;
- la cronologia KeePassXC non viene migrata;
- le icone personalizzate non vengono migrate;
- schemi URL arbitrari non diventano automaticamente azioni eseguibili;
- le opzioni SSH/RDP molto specifiche possono richiedere correzione manuale;
- i riferimenti supportati sono il sottoinsieme UUID {REF:U@I:UUID} e {REF:P@I:UUID};
- il file XML esportato è in chiaro.

L'importazione esegue una migrazione UUID a due passaggi: conserva gli UUID quando possibile, risolve collisioni e riscrive i riferimenti. --dry-run valida riferimenti, cicli e conflitti senza scrivere le voci.

## Esportazione di una voce

CLI:

    keys-ng export-entry VAULT ENTRY_UUID entry.xml

TUI: selezionare la voce e premere X.

GUI: usare Entry → Export as KeePassXC XML….

Per una singola voce i riferimenti username/password vengono risolti così che l'esportazione sia autonoma.

## Esportazione del vault

    keys-ng export-vault VAULT full-vault.xml

L'XML contiene segreti in chiaro: proteggerlo, usarlo solo per il trasferimento e cancellarlo in modo sicuro dopo l'importazione.