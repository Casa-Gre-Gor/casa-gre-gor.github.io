# Migrazione da Jekyll + CloudCannon a Hugo + Pages CMS

8 dicembre 2026. Il vecchio sito era nel repository `casagregor/casagregor.github.io` (account separato),
con Jekyll e CloudCannon. Il nuovo è in `Casa-Gre-Gor/casa-gre-gor.github.io`, nell'organizzazione
GitHub dell'associazione. La cronologia del vecchio repository non è stata conservata.

## Cosa è stato portato

- Le pagine Home, Donare, Fare, Chi siamo, Privacy, Statuto, Credits: testi identici
  (apostrofi e virgolette tipografiche compresi). Privacy e Statuto convertiti da HTML a Markdown.
- Le 18 persone di `_staff_members` → `data/persone.yml`; i dati di `_data/company.yml` → `data/associazione.yml`.
- Le icone SVG, i caratteri Open Sans, il logo, le favicon.
- Le fotografie, convertite in JPG e rimpicciolite (da 7,2 MB a 1,2 MB); il sito poi le serve in WebP.
- Lo stile: verde #5AB1A4, Open Sans leggero, schede con icona, citazione, piè di pagina nero.

## Cosa è cambiato

- Corretti due refusi: «ll Centro di Ascolto» → «Il Centro di Ascolto», «Viceipresidente» → «Vicepresidente».
- Tolta la pagina `form.html` (modulo Formspree non collegato da nessuna parte).
- Credits aggiornati: Hugo, GitHub Pages e Pages CMS al posto di Jekyll, CloudCannon e MailChimp.
- Aggiunte le anteprime per la condivisione (Open Graph) e i testi alternativi delle immagini.
- Gli URL restano gli stessi: `/donare/`, `/fare/`, `/chisiamo/`, `/privacy/`, `/statuto/`, `/credits/`.
- Le persone di Chi siamo sono messe in ordine alfabetico dal sito: l'ordine nel file non conta.
- Le parti di una pagina lasciate vuote non compaiono (Pages CMS le salva comunque nel front matter,
  per esempio `apertura: {pulsante: {}}`).

## Cosa è stato aggiunto dopo: le notizie

- Sezione `/notizie/` con elenco (12 per pagina), pagina della singola notizia con il riquadro
  «Come donare», le ultime 3 in home e il feed RSS `/notizie/index.xml`. Voce «Notizie» nel menu.
- Pubblicate come prime notizie le lettere ai sostenitori 2024, 2025 e 2026, ricavate dai PDF:
  il testo è quello delle lettere, i grafici sono le immagini estratte dai PDF; il blocco finale
  con IBAN e 5x1000 è sostituito dal riquadro che porta alla pagina Donare.
- In Pages CMS le notizie sono una *collection* (si possono creare e cancellare) con il campo **Bozza**
  (`draft: true`): le bozze non vengono pubblicate.
- Da verificare alla prossima notizia: come passa un testo incollato da Word.

## Come è stato messo online

1. File caricati nel repository nuovo; **Settings → Pages → Source: GitHub Actions**
   (nessun workflow suggerito da GitHub: il workflow è già in `.github/workflows/hugo.yml`).
   La prima esecuzione, partita prima di attivare Pages, è fallita: è bastato rilanciarla.
2. Nel repository vecchio tolto il dominio personalizzato (un dominio può stare su un solo repository).
3. DNS su Register.it aggiornato (vedi sotto).
4. Nel repository nuovo: Custom domain `casagregor.org` → «DNS check successful» → **Enforce HTTPS**.
5. Rilanciato il workflow: la pubblicazione precedente era stata fatta con l'indirizzo
   `casa-gre-gor.github.io`, che finiva negli indirizzi canonici e nelle anteprime di condivisione.
6. Dominio verificato nell'organizzazione (Settings → Pages → Add a domain, record TXT nel DNS).
   Così nessun altro può usare casagregor.org su GitHub.
7. Pages CMS installato sull'organizzazione **solo** per `casa-gre-gor.github.io`; invitato il primo volontario.
8. Cancellati il repository vecchio e gli account vecchi.

Il passaggio dal vecchio al nuovo sito ha comportato pochi minuti di disservizio, messi in conto:
il dominio va tolto dal repository vecchio prima di poterlo assegnare a quello nuovo.

## Stato finale del DNS

Record del sito (gestiti su Register.it):

| Nome | Tipo | Valore |
|---|---|---|
| @ | A | 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153 |
| @ | AAAA | 2606:50c0:8000::153, 2606:50c0:8001::153, 2606:50c0:8002::153, 2606:50c0:8003::153 |
| www | CNAME | casa-gre-gor.github.io |
| (nome indicato da GitHub) | TXT | codice di verifica del dominio per l'organizzazione |

Prima della migrazione c'erano solo i record A: i record AAAA (IPv6) e il CNAME di `www`
(che prima non esisteva) sono stati aggiunti.

Pulizia fatta nello stesso momento:

- tolti i record di **Mailchimp**, usato in passato per il modulo di iscrizione del sito e poi abbandonato
  per non trasferire dati fuori dall'UE: il CNAME `k1._domainkey` e `include:servers.mcsv.net` nell'SPF;
- tolti `ftp` e `test`, residui che puntavano al dominio principale.

Restano, e non vanno toccati senza sapere cosa si fa, i record della posta:

- **Register.it**: MX, `pop`, `authsmtp`, `autoconfig`, `_autodiscover`, e `include:spf.webapps.net` nell'SPF;
- **Google**, che gestisce la casella: `include:_spf.google.com` nell'SPF;
- **Brevo**, per le email a soci e sostenitori: `brevo-code`, la chiave DKIM `mail._domainkey` (molto probabilmente di Brevo)
  e i rapporti DMARC;
- la **PEC** (`pec`).

SPF attuale: `v=spf1 include:spf.webapps.net include:_spf.google.com ~all`
