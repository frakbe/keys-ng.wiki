# Migrazione da un vault Keys legacy

Keys NG può migrare un albero KEYROOT della versione Keys 1.0.1.

## Verifica preliminare

    keys-ng migrate-legacy OLD_KEYROOT NEW_VAULT --dry-run

La simulazione non modifica né la sorgente né il vault destinazione e segnala i record non riconosciuti.

## Migrazione

    keys-ng migrate-legacy OLD_KEYROOT NEW_VAULT --verify

La struttura delle directory legacy diventa una struttura di cartelle logiche cifrate. I record vengono convertiti nel modello Keys NG e salvati come file cifrati indipendenti.

## Sicurezza e limiti

Il migratore non esegue né fa source dei vecchi record Bash. Analizza esclusivamente il sottoinsieme di assegnamenti noto e valido per Keys 1.0.1.

La directory legacy non viene modificata. Conservare comunque un backup della sorgente fino alla verifica manuale del nuovo vault.