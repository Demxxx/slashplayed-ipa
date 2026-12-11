# Slashplayed IPA

Build non firmata di [Slashplayed](https://github.com/paulstraw/slashplayed), il launcher
che permette di usare il client Mac di World of Warcraft su iPhone e iPad.

File: `Slashplayed.ipa` (12 MB)

## Cosa è il file

Un pacchetto IPA compilato dai sorgenti di `paulstraw/slashplayed` con Xcode 27.2,
architettura `arm64`, senza firma (build ad-hoc). Non è distribuito da Blizzard e non
contiene codice di Blizzard: il client del gioco viene scaricato dall'app al primo avvio.

## Requisiti

- iPhone o iPad con **iOS 26 o versioni successive**.
- Un account **Battle.net con abbonamento attivo**.
- **LocalDevVPN attiva** sul telefono (l'app la richiede per funzionare).

## Come si installa

L'IPA non è firmata, quindi serve un programma che la firmi con il tuo Apple ID.

1. **Feather**: aggiungi l'URL diretto del file nella sezione delle sorgenti IPA,
   poi installa. Feather firma con l'Apple ID già configurato nell'app.
2. **Sideloadly** (Mac o Windows): collega l'iPhone col cavo, trascina
   `Slashplayed.ipa`, inserisci il tuo Apple ID e avvia.
3. **AltStore** o **SideStore**: stesso principio, serve il cavo la prima volta.

Il cavo serve solo la prima volta, per installare e configurare il programma.
Con un **Apple ID gratuito la firma dura 7 giorni**: dopo devi rifirmare l'app.
Con un account Apple Developer a pagamento la firma dura un anno.

Dopo l'installazione, attiva la fiducia per lo sviluppatore in
Impostazioni > Generali > VPN e gestione dispositivo.

## Hash del file

```
SHA-256: f6bae5f4deef20abecebd4452ced825099977f8390de08112253f26ad4566101
```

Per controllarlo sul Mac:

```bash
shasum -a 256 Slashplayed.ipa
```
