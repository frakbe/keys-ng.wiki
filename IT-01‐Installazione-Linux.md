# Installazione su GNU/Linux

## Prerequisiti

Installare Python 3.11 o superiore, GnuPG e gpg-agent. Per compilare il Flatpak servono anche flatpak e flatpak-builder.

## Installazione tramite wheel

    python3 -m venv ~/.venvs/keys-ng
    . ~/.venvs/keys-ng/bin/activate
    python -m pip install keys_ng-0.1.25-py3-none-any.whl

Per installare le dipendenze opzionali delle interfacce:

    python -m pip install 'keys-ng[gui,tui,qr]'

Il wheel è multipiattaforma; GnuPG resta una dipendenza del sistema.

## Installazione tramite Flatpak

    flatpak install --user Keys-NG-0.1.25.flatpak
    flatpak run org.keysng.KeysNG

Il comando predefinito avvia la GUI. Il Flatpak delega GnuPG, SSH e RDP al sistema host tramite flatpak-spawn --host. Il sistema host deve quindi fornire le chiavi GnuPG, l'agent, il terminale SSH e il client RDP.

## Avvio e integrazione desktop

    keys-ng-gui
    keys-ng-tui ~/vaults/personale
    keys-ng doctor
    keys-ng desktop install

L'integrazione può essere verificata o rimossa con keys-ng desktop status e keys-ng desktop uninstall.