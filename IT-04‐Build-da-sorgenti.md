# Compilazione da sorgenti

Eseguire i comandi dalla radice del repository.

## Ambiente Python e wheel

    python3 -m venv .venv
    . .venv/bin/activate
    python -m pip install --upgrade pip
    python -m pip install -e '.[gui,tui,qr]'
    python -m pip install build briefcase
    python -m build --wheel

Il file viene creato in dist/, ad esempio dist/keys_ng-0.1.25-py3-none-any.whl.

## MSI Windows con Briefcase

Su Windows, oppure su un runner Windows:

    py -m pip install briefcase
    briefcase create windows -a keys_ng
    briefcase build windows -a keys_ng
    briefcase package windows -a keys_ng -p msi

## Pacchetto nativo macOS

Su macOS:

    python3 -m pip install briefcase
    briefcase create macOS -a keys_ng
    briefcase build macOS -a keys_ng
    briefcase package macOS -a keys_ng -p dmg

Il risultato è un'app bundle distribuita tramite DMG. CLI e TUI restano disponibili tramite wheel.

## Flatpak GNU/Linux

Installare flatpak, flatpak-builder, Python e git, poi generare le sorgenti offline:

    git clone https://github.com/flatpak/flatpak-builder-tools .flatpak-builder-tools
    python3 -m venv .flatpak-tools-venv
    . .flatpak-tools-venv/bin/activate
    python -m pip install --upgrade pip requirements-parser
    FLATPAK_PYTHON=.flatpak-tools-venv/bin/python sh packaging/flatpak/generate-python-sources.sh
    deactivate

In alternativa si può usare l'installazione Python utente:

    python3 -m pip install --user --upgrade pip requirements-parser
    FLATPAK_PYTHON=python3 sh packaging/flatpak/generate-python-sources.sh

Costruzione e installazione locale:

    flatpak-builder --user --install --force-clean build-flatpak packaging/flatpak/org.keysng.KeysNG.yml

Per creare un file redistribuibile:

    rm -rf repo-flatpak build-flatpak
    flatpak-builder --repo=repo-flatpak --force-clean build-flatpak packaging/flatpak/org.keysng.KeysNG.yml
    flatpak build-bundle repo-flatpak Keys-NG-0.1.25.flatpak org.keysng.KeysNG --runtime-repo=https://dl.flathub.org/repo/flathub.flatpakrepo
    sha256sum Keys-NG-0.1.25.flatpak > SHA256SUMS

Avvio delle tre interfacce:

    flatpak run org.keysng.KeysNG
    flatpak run --command=keys-ng-gui org.keysng.KeysNG
    flatpak run --command=keys-ng-tui org.keysng.KeysNG ~/vaults/personale
    flatpak run --command=keys-ng org.keysng.KeysNG --help