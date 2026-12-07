# Migrazione da Jekyll + CloudCannon a Hugo + Pages CMS

Dicembre 2026. Il vecchio sito era nel repository `casagregor/casagregor.github.io` (account separato),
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

## Passaggi per mettere online

1. Caricare i file nel repository nuovo:
   ```bash
   cd casa-gre-gor.github.io
   git init -b main      # se non è già un clone
   git remote add origin git@github.com:Casa-Gre-Gor/casa-gre-gor.github.io.git
   git add . && git commit -m "Sito in Hugo"
   git push -u origin main
   ```
2. Nel repository nuovo: **Settings → Pages → Source: GitHub Actions**. Attendere che l'Action
   finisca e controllare il sito su <https://casa-gre-gor.github.io/>.
3. Nell'organizzazione: **Settings → Pages → Add a domain** `casagregor.org`, e aggiungere nel DNS
   il record TXT che GitHub indica. Così nessun altro può usare il dominio su GitHub.
4. Nel repository **vecchio**: Settings → Pages → togliere il dominio personalizzato
   (un dominio può stare su un solo repository).
5. Nel repository **nuovo**: Settings → Pages → Custom domain `casagregor.org`.
6. Controllare il DNS (come per zerzura.it):

   | Nome | Tipo | Valore |
   |---|---|---|
   | @ | A | 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153 |
   | @ | AAAA | 2606:50c0:8000::153, 2606:50c0:8001::153, 2606:50c0:8002::153, 2606:50c0:8003::153 |
   | www | CNAME | casa-gre-gor.github.io |

   I record A/AAAA non cambiano rispetto a prima; cambia solo il CNAME di `www`
   (presumibilmente oggi punta a `casagregor.github.io`: verificarlo nel pannello DNS).
7. Quando GitHub mostra «DNS check successful», attivare **Enforce HTTPS**.
8. Installare Pages CMS sull'organizzazione (app.pagescms.org → installare la GitHub App
   **solo** su `casa-gre-gor.github.io`) e provare una modifica.
9. Dopo qualche settimana senza problemi: cancellare il repository vecchio e, se non serve ad altro,
   l'account `casagregor`. Disattivare CloudCannon.
