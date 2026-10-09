# Inbox e voci standalone

L'inbox permette a un utente di preparare una singola voce cifrata per il vault di un altro utente senza possedere il vault destinatario.

## Modello di sicurezza

Il mittente usa la chiave pubblica del destinatario. Il file risultante è un oggetto .gpg standalone e non contiene il vault. La firma è opzionale:

- con firma, il destinatario può verificare anche l'identità del mittente;
- senza firma, il destinatario deve approvare esplicitamente l'importazione con --accept-unsigned.

La chiave privata del destinatario non viene mai richiesta al mittente.

## Creazione dalla CLI

Con una chiave pubblica già nel keyring:

    keys-ng inbox-create --recipient DESTINATARIO_FINGERPRINT --signer MITTENTE_FINGERPRINT --output voce.gpg --title 'Server di test' --username admin --ssh-host server.example.org

Oppure importando un file di chiave pubblica in un keyring temporaneo:

    keys-ng inbox-create --public-key destinatario-public.asc --output voce.gpg --title 'Account condiviso' --username user

La modalità --public-key è isolata e non può essere combinata con --signer; per firmare è necessario usare una chiave pubblica destinataria già presente nel keyring locale e una propria chiave privata.

Il file prodotto va trasferito al destinatario e copiato nella directory inbox/ del vault.

## Creazione dalla GUI e dalla TUI

Selezionare una voce già presente nel proprio vault e scegliere l'esportazione standalone:

- GUI: azione Export standalone dal menu della voce;
- TUI: selezionare la voce e premere s.

La procedura guidata:

1. elenca le chiavi pubbliche di cifratura disponibili in GnuPG;
2. consente di importare un file di chiave pubblica;
3. chiede se usare la propria chiave privata per firmare;
4. chiede il percorso di salvataggio;
5. genera il file standalone cifrato.

L'originale nel vault non viene modificato.

## Importazione nel vault destinatario

Il destinatario copia il file in VAULT/inbox/ e verifica i firmatari autorizzati:

    keys-ng trust list VAULT
    keys-ng import-inbox VAULT

Se la voce è firmata, il firmatario deve essere autorizzato nel vault. Per autorizzare una fingerprint:

    keys-ng trust add VAULT MITTENTE_FINGERPRINT

Poi ripetere l'importazione. Per una voce intenzionalmente non firmata:

    keys-ng import-inbox VAULT --accept-unsigned

Dopo la verifica, Keys NG re-cifra e salva la voce con i destinatari e il firmatario normali del vault. L'oggetto inbox originale viene rimosso, salvo l'uso di --keep.

    keys-ng import-inbox VAULT --keep

Non importare file ricevuti da fonti non verificate senza controllare titolo, contenuti e firma.