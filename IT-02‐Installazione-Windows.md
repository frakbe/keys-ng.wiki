# Installazione su Windows

## MSI

Il pacchetto MSI viene prodotto con Briefcase. Scaricare l'MSI della release e installarlo con il programma di installazione di Windows.

Esistono tre pacchetti nativi, per GUI, TUI e CLI. Possono anche essere installati tutti assieme. In alternativa è sempre possibile utilizzare il pacchetto wheel in un ambiente Python:

    py -m venv %USERPROFILE%\venvs\keys-ng
    %USERPROFILE%\venvs\keys-ng\Scripts\activate
    py -m pip install keys_ng-0.1.25-py3-none-any.whl

Su Windows, GnuPG non è presente di default nel sistema, occorre quindi installarlo (si consiglia [GPG4WIN](https://www.gpg4win.org/).
La configurazione di GPG4WIN e di Kleopatra non fa parte di questo manuale. Keys-NG dovrebbe riuscire a trovare nativamente il percorso di installazione di gpg e gpg-agent, altrimenti è possibile impostare direttamente il percorso dei binari nelle preferenze e controllarli con il comando da CLI ``keys-ng doctor``.

## Avvio

    keys-ng-gui.exe
    keys-ng-tui.exe C:\Users\utente\vault
    keys-ng.exe doctor

I nomi effettivi degli eseguibili possono dipendere dal metodo di installazione e dall'ambiente Python attivo.