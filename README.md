# casagregor.org

Il sito di **Casa Gre.Gor. APS**, costruito con [Hugo](https://gohugo.io/) e pubblicato con GitHub Pages.
I testi si modificano dal browser (anche dal telefono) con [Pages CMS](https://app.pagescms.org/).

## Per i volontari: modificare il sito

1. Andare su <https://app.pagescms.org/> ed entrare (con l'email dell'invito oppure con GitHub).
2. Scegliere il sito **casa-gre-gor.github.io**.
3. A sinistra ci sono le **Notizie**, le pagine (Home, Donare, Fare, Chi siamo, Privacy, Statuto, Credits),
   l'elenco delle **Persone** e i **Dati dell'associazione** (quelli del piè di pagina).
4. Modificare e premere **Save**. Dopo un paio di minuti la modifica è online.

Per una nuova notizia: **Notizie → Add an entry**, poi titolo, data, un riassunto di una o due frasi,
un'immagine (con la sua descrizione) e il testo. Nel testo si possono inserire anche altre immagini.

Ogni pagina è fatta di parti, tutte facoltative: una parte vuota semplicemente non compare.

| Parte | Cosa è | Dove si vede oggi |
|---|---|---|
| Apertura | titolo, testo, immagine e un pulsante in cima | Home, Fare, Chi siamo, Credits |
| Schede con icona | tre riquadri con icona, titolo e testo | Home, Donare |
| Sezioni con immagine | titolo e testo con un'immagine a destra o a sinistra | Home, Donare, Fare |
| Citazione | la frase con la foto dell'autore | Home |
| Mostra le persone | l'elenco delle persone con foto e ruolo | Chi siamo |
| Testo in fondo | un testo libero, anche lungo | Donare, Privacy, Statuto |

Consigli:

- Le immagini: meglio foto orizzontali, di qualsiasi dimensione (il sito le rimpicciolisce da solo).
  Scrivere sempre la *descrizione dell'immagine*, serve a chi usa un lettore di schermo.
- I link verso altre pagine del sito si scrivono così: `/donare/`, `/fare/`, `/chisiamo/`, `/privacy/`.
- Le icone disponibili: food (posate), population (persone), conditions (cuore), clock (orologio),
  gift (regalo), euro, economy (grafico).
- Se due persone modificano la stessa pagina nello stesso momento, Pages CMS avvisa la seconda:
  basta ricaricare la pagina e rifare la modifica.

## Per chi gestisce il sito

### Com'è fatto

```
content/          le pagine (front matter a blocchi + testo libero)
data/             persone.yml e associazione.yml
assets/images/    tutte le immagini (anche quelle caricate da Pages CMS)
assets/icone/     le icone SVG delle schede
assets/css/       stile.css: colori e caratteri sono in cima al file
layouts/          baseof.html, home.html, page.html, 404.html
layouts/_partials pagina.html (i blocchi), immagine.html, meta.html, piede.html
static/           favicon, caratteri, CNAME
.pages.yml        cosa si vede in Pages CMS
.github/workflows/hugo.yml   pubblicazione automatica
```

Le immagini stanno in `assets/images` e sono pubblicate anche così come sono in `/images/`
(vedi i `module.mounts` in `hugo.toml`): le pagine usano versioni ridimensionate in WebP,
mentre un'immagine inserita dentro un testo funziona con il suo percorso `/images/nome.jpg`.

Le persone della sezione "Chi Siamo" compaiono in ordine alfabetico da sole: un nuovo nome si può aggiungere in fondo.

### Provare in locale

```bash
hugo server        # poi aprire http://localhost:1313
```

Serve Hugo **extended** 0.152.2 (la stessa versione indicata nel workflow).
Per aggiornare Hugo: cambiare `HUGO_VERSION` in `.github/workflows/hugo.yml` e aggiornare quello locale.

### Aggiungere un volontario a Pages CMS

Da Pages CMS, nel sito, **Settings → Collaborators**, inserire l'email: riceve un invito e
non ha bisogno di un account GitHub. Le sue modifiche risultano fatte da lui nella cronologia.

### Il menu

Il menu (Donare, Fare, Chi Siamo) è in `hugo.toml`, sezione `[menus]`.

### Le notizie

- Sono in `content/notizie/`, un file per notizia; in Pages CMS sono la voce **Notizie**,
  dove i volontari possono anche crearne di nuove (il nome del file viene dal titolo).
- Elenco: `/notizie/` (layout `layouts/section.html`), 12 per pagina dalla più recente.
  Singola notizia: `layouts/notizie/page.html`, con in fondo il riquadro «Come donare».
- In home le ultime 3 compaiono se è attivo *Mostra le ultime 3 notizie* (`mostra_notizie: true`).
- Feed RSS: `/notizie/index.xml` (`layouts/section.rss.xml`).
- Il *Riassunto* e l'*Immagine* di una notizia servono per l'elenco e per le anteprime nelle condivisioni.
