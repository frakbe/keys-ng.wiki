# Installazione su Windows

## MSI

Il pacchetto MSI viene prodotto con Briefcase. Scaricare l'MSI della release e installarlo con il programma di installazione di Windows.

Il pacchetto nativo è rivolto principalmente alla GUI. Per usare CLI e TUI con lo stesso vault, installare anche il wheel in un ambiente Python:

    py -m venv %USERPROFILE%\venvs\keys-ng
    %USERPROFILE%\venvs\keys-ng\Scripts\activate
    py -m pip install keys_ng-0.1.25-py3-none-any.whl

Installare GnuPG separatamente e verificare il percorso nelle preferenze oppure con keys-ng doctor.

## Avvio

    keys-ng-gui.exe
    keys-ng-tui.exe C:\Users\utente\vault
    keys-ng.exe doctor

I nomi effettivi degli eseguibili possono dipendere dal metodo di installazione e dall'ambiente Python attivo.