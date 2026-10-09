# Guida alla GUI
<img width="1181" height="775" alt="Schermata del 2026-10-09 09-24-55" src="https://github.com/user-attachments/assets/b2e8fbf8-04e5-4437-a500-b30fcfe61e5c" />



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

<img width="711" height="663" alt="immagine" src="https://github.com/user-attachments/assets/18bf953e-6e5c-42a6-a302-09e3815ddd19" />

<img width="711" height="663" alt="immagine" src="https://github.com/user-attachments/assets/99a0f09c-a4e0-4812-933e-c84f3a95aa6c" />

Le opzioni SSH/RDP sono argv, non comandi shell. Per esempio, due argomenti distinti devono essere inseriti su due righe distinte.


<img width="724" height="660" alt="immagine" src="https://github.com/user-attachments/assets/31f7a27d-3901-4d16-a342-343ee7f021b7" />

<img width="721" height="662" alt="immagine" src="https://github.com/user-attachments/assets/808ec48c-d99c-4264-bdc2-0e714c0f8a7d" />


## Voci e cartelle

La GUI supporta creazione, modifica, spostamento ed eliminazione di voci e cartelle. Il tipo della voce può essere generico, Web/URL, SSH o RDP. Sono disponibili password generate, TOTP, tags, note, riferimenti UUID e azioni strutturate.



<img width="493" height="628" alt="immagine" src="https://github.com/user-attachments/assets/0f33c4b3-7f36-42dc-a3b5-fb814bc4689b" />

Dal menu Entry è possibile esportare la voce in XML KeePassXC o avviare l'esportazione standalone. L'esportazione standalone è guidata e permette di scegliere una chiave pubblica importata da file o già presente nel keyring.