# Guida alla TUI

<img width="1699" height="952" alt="immagine" src="https://github.com/user-attachments/assets/9b8c34ca-0bc8-49da-9fac-e5fb64d6c8e1" />


Avviare la TUI con:

    keys-ng-tui ~/vaults/personale

È possibile usare keys-ng-tui version per verificare la versione senza aprire Textual.

## Scorciatoie principali

- ?: help in linea
- F2: Preferenze
- F3: firmatari trusted
- F5: apri vault
- F6: vault recenti
- F7: importa KeePassXC
- F8: esporta il vault in XML
- F9: hard lock
- N: nuova voce
- Ctrl+D: nuova cartella
- E: modifica voce o rinomina cartella
- M: sposta voce o cartella
- Delete: elimina dopo conferma
- X: esporta la voce in XML KeePassXC
- s: esporta la voce come standalone cifrata
- Ctrl+U, Ctrl+B, Ctrl+C, Ctrl+T: copia URL, username, password e TOTP
- Ctrl+N: copia le note
- Ctrl+L: lock del vault
- Ctrl+P: unlock del vault

## Preferenze

La schermata F2 modifica lo stesso file TOML usato dalla GUI. Comprende lingua, vista iniziale, blocco automatico, backend crittografico, eseguibili GnuPG, verifica GnuPG, timeout clipboard, avviso TUI, terminale SSH e opzioni SSH, oltre a client e opzioni RDP per Linux, Windows e macOS.

Le opzioni launcher sono una per riga e diventano singoli elementi argv. Non inserire una riga completa di shell.

## Voci

Il dettaglio mostra UUID, tipo, username, password, note, TOTP, tags e azioni. La modifica usa la validazione comune a GUI e TUI. I riferimenti UUID vengono risolti quando si copia un valore o si avvia un'azione.

L'esportazione standalone guidata (s) richiede una chiave pubblica destinataria, permette di scegliere la firma con la propria chiave e chiede il percorso di salvataggio. Per l'intero flusso vedere Inbox.md.