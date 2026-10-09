# Gestione avanzata del vault

Queste operazioni sono disponibili principalmente dalla CLI.

## Reindicizzazione

    keys-ng reindex VAULT

Ricostruisce il catalogo cifrato leggendo i record cifrati del vault. Usarlo quando il catalogo non riflette una modifica o dopo un recupero manuale dei file.

## Controllo del catalogo

    keys-ng catalog-health VAULT

Controlla coerenza tra catalogo, record e cartelle. Correggere prima eventuali errori di filesystem o backup; usare reindex per ricostruire il catalogo quando appropriato.

## Diagnostica

    keys-ng doctor

Controlla versione, Python, GnuPG, gpgconf, backend crittografico e dipendenze opzionali desktop. I controlli opzionali possono produrre avvisi senza rendere fallito il comando.

## Integrazione desktop

    keys-ng desktop install
    keys-ng desktop status
    keys-ng desktop uninstall

L'integrazione è per utente e non richiede privilegi amministrativi. Su Linux installa un file .desktop e un'icona hicolor; su Windows un collegamento nel menu Start; su macOS un launcher in ~/Applications/Keys NG.app.

## Lock

    keys-ng lock
    keys-ng lock --hard

La CLI è stateless; --hard cancella la cache di autorizzazione dell'agent GnuPG. Poiché l'agent è condiviso dalla sessione utente, l'hard lock ha effetto globale.

## Firmatari trusted dell'inbox

    keys-ng trust list VAULT
    keys-ng trust add VAULT FINGERPRINT
    keys-ng trust remove VAULT FINGERPRINT

Usare fingerprint complete. La gestione dei firmatari trusted deve essere accompagnata da una verifica indipendente dell'identità della chiave.