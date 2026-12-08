# casagregor.org

Il sito di **Casa Gre.Gor. APS**, costruito con [Hugo](https://gohugo.io/) e pubblicato con GitHub Pages.
I testi si modificano dal browser (anche dal telefono) con [Pages CMS](https://app.pagescms.org/).

## Per i volontari: modificare il sito

### Entrare

1. Andare su <https://app.pagescms.org/> ed entrare con l'email dell'invito (oppure con GitHub, chi ce l'ha).
   Funziona anche dal telefono.
2. Scegliere il sito **casa-gre-gor.github.io**.
3. A sinistra ci sono:
   - **Notizie**: si possono creare, modificare e cancellare;
   - le pagine (Home, Donare, Fare, Chi siamo, Privacy, Statuto, Credits): si possono solo modificare;
   - **Persone**: l'elenco di Chi siamo;
   - **Dati dell'associazione**: quelli del piè di pagina;
   - **Media**: tutte le immagini caricate.
4. Modificare e premere **Save**. Dopo due o tre minuti la modifica è online
   (se non si vede, ricaricare la pagina del sito o aspettare ancora un minuto).

Ogni salvataggio viene conservato: se si sbaglia qualcosa, non si perde nulla.
Basta avvisare chi gestisce il sito, che può tornare alla versione precedente.

### Scrivere una notizia

1. Aprire **Notizie** e aggiungere una nuova voce.
2. Compilare:
   - **Titolo**: breve e chiaro, senza scrivere tutto in maiuscolo.
     Dal titolo nasce l'indirizzo della notizia (es. `/notizie/festa-di-primavera/`).
   - **Data**: quella del giorno in cui si pubblica. Le notizie sono in ordine di data.
   - **Bozza**: attivarla finché la notizia non è pronta. Una bozza non compare sul sito,
     ma non è segreta (il testo si può leggere su GitHub): niente informazioni riservate.
   - **Riassunto**: una o due frasi. Compare nell'elenco delle notizie, in home e nelle anteprime
     quando qualcuno condivide la notizia su WhatsApp o sui social.
   - **Immagine** e **descrizione dell'immagine**: l'immagine dell'elenco e delle condivisioni.
   - **Testo**: la notizia vera e propria. Si può usare il grassetto, il corsivo, i titoletti,
     gli elenchi, i link e inserire altre immagini.
3. Salvare. Quando è pronta, togliere **Bozza** e salvare di nuovo.

Una volta pubblicata, **non rinominare il file** della notizia: cambierebbe il suo indirizzo e i link
già condivisi smetterebbero di funzionare. Il titolo invece si può correggere quando si vuole.

### Copiare un testo da Word o da Google Docs

Si può incollare direttamente nel campo **Testo**. Di solito passano paragrafi, grassetto, corsivo,
elenchi e link; si perdono caratteri, colori, dimensioni e allineamenti (il sito usa il suo stile).
Le immagini **non** passano col copia e incolla: vanno inserite a parte con il pulsante immagine.
Dopo aver incollato, conviene rileggere e salvare prima in bozza.

### Le immagini

- Per le foto va bene qualsiasi dimensione (il sito le rimpicciolisce da solo), meglio se orizzontali
  e sotto i 5 MB. Per i grafici va bene il PNG.
- Scrivere sempre la **descrizione dell'immagine**: serve a chi usa un lettore di schermo
  e a chi ha la connessione lenta. Basta una frase su cosa si vede.
- **Persone nelle foto**: pubblicare volti riconoscibili solo con il loro consenso; mai foto
  di minori o di persone assistite in cui siano riconoscibili.
- Mai dati personali delle persone assistite (nomi, indirizzi, situazioni riconoscibili), neanche nel testo.

### Le pagine

Ogni pagina è fatta di parti, tutte facoltative: una parte vuota semplicemente non compare.

| Parte | Cosa è | Dove si vede oggi |
|---|---|---|
| Apertura | titolo, testo, immagine e un pulsante in cima | Home, Fare, Chi siamo, Credits |
| Schede con icona | tre riquadri con icona, titolo e testo | Home, Donare |
| Sezioni con immagine | titolo e testo con un'immagine a destra o a sinistra | Home, Donare, Fare |
| Ultime notizie | le 3 notizie più recenti | Home |
| Citazione | la frase con la foto dell'autore | Home |
| Mostra le persone | l'elenco delle persone con foto e ruolo | Chi siamo |
| Testo in fondo | un testo libero, anche lungo | Donare, Privacy, Statuto |

- I link verso altre pagine del sito si scrivono così: `/donare/`, `/fare/`, `/chisiamo/`, `/notizie/`.
  Quelli verso altri siti con l'indirizzo completo (`https://…`).
- Le icone disponibili: food (posate), population (persone), conditions (cuore), clock (orologio),
  gift (regalo), euro, economy (grafico).
- **Persone**: l'ordine alfabetico lo fa il sito, un nome nuovo si può aggiungere in fondo.
  Per le foto vale quanto detto sopra: solo con il consenso della persona.

### Se qualcosa non va

- Se due persone modificano la stessa pagina nello stesso momento, Pages CMS avvisa la seconda:
  copiare da parte il proprio testo, ricaricare la pagina e rifare la modifica.
- Se dopo dieci minuti la modifica non si vede sul sito, o compare un errore, avvisare chi gestisce
  il sito: di solito basta un attimo per sistemare.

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
