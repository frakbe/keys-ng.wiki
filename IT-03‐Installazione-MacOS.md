# Installazione su macOS

## Pacchetto nativo

Il workflow del progetto produce un'applicazione macOS e un'immagine DMG con Briefcase:

    briefcase create macOS -a keys_ng
    briefcase build macOS -a keys_ng
    briefcase package macOS -a keys_ng -p dmg

Aprire il DMG e trascinare Keys NG.app nella posizione desiderata.

## Wheel multipiattaforma

    python3 -m venv ~/.venvs/keys-ng
    . ~/.venvs/keys-ng/bin/activate
    python -m pip install keys_ng-0.1.25-py3-none-any.whl

Installare GnuPG separatamente. Il client RDP e il terminale SSH sono configurabili nelle preferenze.

## Avvio

    keys-ng-gui
    keys-ng-tui ~/vaults/personale
    keys-ng doctor