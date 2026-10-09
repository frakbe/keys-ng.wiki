# Guida alla GUI

Avviare la GUI con:

    keys-ng-gui
    keys-ng-gui ~/vaults/personale ~/vaults/lavoro

La GUI consente di aprire più vault in schede verticali. Ogni vault mantiene catalogo, stato di selezione e lock indipendenti; l'hard lock del processo resta globale perché agisce sul gpg-agent.

## Menu e scorciatoie

- Ctrl+F: ricerca
- Ctrl+Shift+O: apri vault
- Ctrl+W: chiudi il vault attivo
- Ctrl+U: copia URL
- Ctrl+B: copia username
- Ctrl+C: copia password
- Ctrl+T: copia TOTP
- Ctrl+N: copia note
- Ctrl+O: avvia URL, SSH o RDP
- Ctrl+Shift+I: copia UUID
- Ctrl+L: lock
- Ctrl+Shift+L: hard lock globale
- Ctrl+P: unlock
- Ctrl+,: Preferenze

## Preferenze

Il dialogo Impostazioni → Preferenze modifica lingua, vista iniziale, blocco automatico, backend GnuPG, eseguibili gpg/gpgconf, verifica GnuPG, timeout clipboard, colori e durata dell'avviso TUI, terminale e opzioni SSH, e client/opzioni RDP per sistema operativo.

Le opzioni SSH/RDP sono argv, non comandi shell. Per esempio, due argomenti distinti devono essere inseriti su due righe distinte.

## Voci e cartelle

La GUI supporta creazione, modifica, spostamento ed eliminazione di voci e cartelle. Il tipo della voce può essere generico, Web/URL, SSH o RDP. Sono disponibili password generate, TOTP, tags, note, riferimenti UUID e azioni strutturate.

Dal menu Entry è possibile esportare la voce in XML KeePassXC o avviare l'esportazione standalone. L'esportazione standalone è guidata e permette di scegliere una chiave pubblica importata da file o già presente nel keyring.