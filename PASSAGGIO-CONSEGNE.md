# Passaggio di consegne – silviagenevro.it

Documento per il nuovo Claude che prende in mano il sito di Silvia Genevro.
Scritto il 12 dicembre 2026, alla fine del lavoro sul vecchio account. Va letto insieme a `CLAUDE.md`, che sta nella radice del repository e contiene le regole operative.

> **Nota:** il repository è pubblico. Da questa versione sono stati tolti le email degli iscritti, il codice del foglio Google, il telefono e la Gmail di Silvia. Dove servono, si chiedono a Marco o si leggono dai connettori.

## 1. Chi sono le persone

**Marco Fernicola** chiede le modifiche. Ha 39 anni e vive tra Torino e Asti. È Coach Ontologico Trasformativo, formatore aziendale e docente antincendio. È il compagno di Silvia.

- Chiamarlo Marco. Lui chiama Claude "Jean Cloud".
- Tono diretto e naturale, niente entusiasmi forzati, liste solo se servono, pensiero laterale.
- Detta spesso a voce, quindi nei messaggi possono esserci errori di trascrizione.
- Ha buona autonomia tecnica da autodidatta: ha costruito lui il sito con Netlify, GitHub, Cloudflare, Ionos e Google Apps Script.
- Il suo sito è marcofernicola.it, fatto da un professionista esterno. Non gli piace e sta pensando di rifarlo.

**Silvia Genevro** è istruttrice di Mindfulness e formatrice di soft skills, ad Asti.

- Gmail e WhatsApp: *[tolti: repository pubblico]*. Il numero WhatsApp usato dal sito è in `src/_data/contatti.json`.
- Instagram: @silvia_genevro.
- Certificazioni: MBSR, Mindfulness Professional Trainer, Mindfulness Basic Training, MAPS for ADHD.
- È formatrice per la salute e sicurezza sul lavoro, abilitata ai sensi del D.I. 6 marzo 2013.
- Ogni tanto scrive lei direttamente.

## 2. Regole d'oro (imparate sul campo)

- **Si pubblica su `main` solo dopo un "pubblica" esplicito.** Prima si lavora sul ramo di sviluppo e si mandano gli screenshot (telefono 390 px e computer 1366 px), poi si aspetta. Un "sì va bene" ambiguo è stato bloccato dal sistema di sicurezza. Se Marco scrive "fai X e pubblica", vale come autorizzazione.
- **Non inventare nulla.** Niente prezzi, date, durate, clienti, numeri o fonti. Se manca un dato si chiede.
- **Le parole di Silvia non si toccano.** Testi e recensioni vanno riportati alla lettera. Si correggono solo i refusi evidenti, e vanno segnalati. Ogni frase scritta da Claude va dichiarata, perché Silvia deve confermarla.
- Niente prezzi sul sito, tranne quelli degli eventi.
- "Mindfulness" con la M maiuscola nei testi. Non negli indirizzi web e nei nomi dei file.
- Zone nei testi visibili: "Asti, Alessandria, Torino, Pinerolo e in tutto il Nord Italia". Torre Pellice compare solo nei dati strutturati e dove si parla di corsi specifici.
- Marco cambia idea spesso, e va bene così. Quando dice "rimettilo com'era" si ripristina esattamente il codice originale, senza reinterpretarlo. Lo stesso vale per "lascialo esattamente così".
- Fonti per il blog: solo fonti molto autorevoli. Se un'informazione non è certa, meglio non metterla.
- **Newsletter: non si invia mai.** Si prepara solo la bozza in Gmail, e l'invio lo fa Silvia.

## 3. Infrastruttura e collegamenti

| Cosa | Dove |
|---|---|
| Sito | https://silviagenevro.it |
| Repository GitHub | `marcofernicola86-arch/silviagenevro-site` (ramo di produzione `main`) |
| Ramo di lavoro usato finora | `claude/silvia-site-description-6r7tny` |
| Hosting | Netlify: build `npm run build`, cartella `_site`, Node 20. Pubblica a ogni push su `main`. |
| Dominio e DNS | Ionos e Cloudflare, gestiti da Marco |
| Statistiche | Cloudflare Web Analytics, senza cookie. Il beacon è in `src/_includes/footer.html`, token `c3f9e4c4d9d242a084932d5e2a32d00f`. |
| Google Search Console | Proprietà silviagenevro.it verificata |
| Bing Webmaster | Configurato importando da Search Console |
| IndexNow (Bing) | Chiave `5f689786bb57f79a900bd2fb34cd96ed`, file `src/5f689786bb57f79a900bd2fb34cd96ed.txt` |
| Scheda Google / recensioni | Tutte le recensioni: https://g.page/r/CR_8HUH1DPyiEAE. Link breve per chiederne una: silviagenevro.it/recensione, che porta al modulo di Google (redirect in `netlify.toml`). |
| Iscrizione newsletter | Google Apps Script all'indirizzo `https://script.google.com/macros/s/AKfycbzqr2T9fAcqCnmaw1OZ6AA5A_raR5WJEGLOASFuJFx7kyhijvGPmJlRYjLnfc-ctF1DZg/exec`. Lo chiamano il modulo `src/_includes/newsletter.html` e il popup in home. Salva sul foglio, avvisa Silvia e manda la mail di benvenuto. **Non toccarlo.** |
| Foglio iscritti | Google Sheets "Newsletter Silvia" (ID *[tolto: repository pubblico]*, si trova su Google Drive con il nome). La scheda "newsletter" raccoglie il modulo attuale, la scheda "old" i vecchi iscritti Zapier del 2025. Vanno usate tutte e due. |
| Vecchio blog | Era su Blogger (blog.silviagenevro.it). I due articoli sono stati trasferiti e i redirect sono in `netlify.toml`. |
| Diari Metta su Amazon | Adulti: https://amzn.eu/d/0hrO9iws (https://www.amazon.it/dp/B0HSHTRL9V). Bambini: https://amzn.eu/d/04zApAi1 (https://www.amazon.it/dp/B0HTP7TW4L). |

Connettori usati nel vecchio account: Gmail di Silvia, Google Drive per leggere il foglio, GitHub. Nel nuovo account vanno ricollegati.

## 4. Come è fatto il sito

**Tecnologia.** Eleventy 2 con template Liquid. Il sorgente è in `src/` e la build esce in `_site/`. La cartella `assets/` viene copiata così com'è.

```
.eleventy.js         filtri: dataIso, dataIt, minutiLettura, linkWhatsapp
netlify.toml         build e redirect
CLAUDE.md            regole operative (da leggere sempre)
src/
  index.html         home
  mbsr.html          Percorsi di gruppo MBSR
  sessioni.html      Sessioni individuali
  aziende.html       Mindfulness in azienda
  mindful-safety.html  Mindful Safety (sicurezza sul lavoro + Mindfulness)
  soft-skills.html   Formazione soft skills
  scuole.html        Mindfulness nelle scuole
  adhd.html          Mindfulness per ADHD
  meditazione.html   meditazione guidata gratuita (video assets/media/meditazione.mp4)
  regolamento.html   regolamento del voucher regalo
  privacy.html, 404.html, robots.txt, sitemap.liquid
  blog/articoli/*.md articoli (AAAA-MM-GG-slug.md → /blog/slug/)
  _data/contatti.json        numero e messaggio WhatsApp
  _data/pagine_sitemap.json  pagine fisse della sitemap con lastmod
  _includes/  header, footer, articolo (layout del blog), newsletter, pulsante-whatsapp, icone/
assets/
  css/style.css      unico foglio di stile; colori e font come variabili in :root
  fonts/             font ospitati sul sito (nessuna richiesta a Google)
  img/corsi/         illustrazioni ad acquerello dei corsi (WebP 600:340)
  img/blog/          copertine e immagini degli articoli (WebP, 1600 px)
  img/illustrazioni/ icone SVG generate da tools/genera-illustrazioni.py
  js/menu.js, media/, pdf/
```

**Stile grafico.**

- Colori dal logo: blu notte `#013260`, testo `#2a3f55`, acqua `#2befc0`, verde `#94ff83`, pulsanti `#0a7565`, sfondo `#fcfdfb`, sfondo tinta `#eef9f5`.
- Titoli di sezione e menu in Montserrat maiuscolo spaziato. Lora per titoli lunghi, citazioni e recensioni. Lato per il testo.
- Solo negli articoli del blog si usano Fredoka (titoli, citazioni in riquadro, chiusura) e Nunito (testo e corsivo), come nei diari Metta. Marco ha scelto di non usarli nel resto del sito.
- Riquadri con bordo sfumato acqua→verde: `border:3px solid transparent; background: linear-gradient(#fff,#fff) padding-box, linear-gradient(90deg,var(--acqua),var(--verde)) border-box`.
- Classi ricorrenti: `formato`, `formato-voce`, `formato-nota`, `attestato-box`, `finanziabile-box`, `rimando-box`, `azioni-chiare` (pulsanti bianchi bordati), `azioni-piene` (pulsanti verdi pieni), `articolo-box`, `articolo-chiusura`.
- Immagini grandi: acquerelli forniti da Marco. Icone piccole: cerchio colorato con simbolo piatto. Testo alternativo sempre.

**Home, ordine delle sezioni.** Hero (solo il logo-immagine senza scritte e la foto dei papaveri), corsi, benefici, chi sono, certificazioni, recensioni, regalo, dal blog, FAQ, newsletter, contatti. C'è anche un popup newsletter, che ricorda l'iscrizione in localStorage con la chiave `sg_newsletter_popup`.

**Riquadri dei corsi in home:** MBSR, Sessioni individuali, Mindfulness in azienda, Mindful Safety, Mindset e soft skills, Workshop e retreat, ADHD, Mindfulness nelle scuole.

**WhatsApp per pagina.** Su ogni pagina si usa `{% include "pulsante-whatsapp.html", su: "sul percorso MBSR" %}`. Il messaggio diventa "Buongiorno, contatto direttamente dal sito internet silviagenevro.it per informazioni sul percorso MBSR.", così Silvia capisce da quale pagina arriva il contatto.

**SEO già in opera.**

- Ogni pagina ha title, description, canonical, og:image.
- Dati strutturati: ProfessionalService con hasOfferCatalog in home, Course su MBSR, BreadcrumbList, FAQPage, BlogPosting automatico negli articoli.
- Sitemap automatica.
- Quando si modifica una pagina fissa, va aggiornata la sua `lastmod` in `pagine_sitemap.json`.

**Redirect (`netlify.toml`):**

- netlify.app → dominio .it;
- vecchio blog → /blog/;
- /admin/ → home;
- /introduttivo/ → /#corsi (il corso "Gestione dello Stress" non c'è più);
- /recensione → modulo recensioni di Google.

## 5. Procedure operative

**Anteprima.** Si copiano `package.json`, `.eleventy.js`, `src` e `assets` in una cartella temporanea, poi:

- `npm install` e `npx eleventy --quiet`;
- si serve `_site` con `python3 -m http.server 8765`;
- si fanno gli screenshot con Playwright a 390 px e a 1366 px, impostando prima `localStorage sg_newsletter_popup={"iscritto":true}` così il popup non copre la pagina;
- si controlla che non ci sia scorrimento orizzontale né errori in console.

**Pubblicazione** (solo dopo "pubblica"):

```
git push -q origin <ramo> && git fetch -q origin main && git merge-base --is-ancestor origin/main HEAD && git push -q origin HEAD:main
```

Poi si verifica con curl sul sito vero, ripetendo finché Netlify non ha finito. Infine si segnalano le pagine a IndexNow:

```
POST https://www.bing.com/indexnow
{"host":"silviagenevro.it","key":"5f689786bb57f79a900bd2fb34cd96ed","keyLocation":"https://silviagenevro.it/5f689786bb57f79a900bd2fb34cd96ed.txt","urlList":[...]}
```

Per le pagine nuove va ricordato a Marco di fare Search Console → Controllo URL → Richiedi indicizzazione.

**Articolo del blog:** la procedura completa è in `CLAUDE.md`. In sintesi:

- file `src/blog/articoli/AAAA-MM-GG-slug.md`;
- front matter con title, description di 140–160 caratteri, date, immagine, immagine_alt, cta_testo, cta_link;
- testo di Silvia alla lettera;
- immagini WebP sotto i 300 KB;
- `senza_invito: true` toglie il riquadro "Ti va di praticare insieme?".

**Nota tecnica.** Dall'ambiente cloud, curl verso silviagenevro.it a volte riceve 403 dal proxy; in quel caso si usa WebFetch. I link amzn.eu senza lo User-Agent di un browser danno 404, ma funzionano normalmente.

## 6. Cronologia del lavoro (novembre–dicembre 2026)

**Rifacimento delle pagine dei servizi** nello stesso stile (apertura con illustrazione, "come funziona", riquadri, contatto): MBSR con i 7 pilastri, ADHD, Sessioni individuali, Aziende, Privacy (aggiornata con Apps Script, nessun cookie, Netlify, Cloudflare), Blog, Regolamento.

**Regolamento voucher:** niente più PayPal. Il voucher si richiede per email, l'importo si personalizza, il voucher arriva via mail con una grafica curata e con fattura.

**Nuova pagina Soft skills**, con il testo di Silvia.

**Nuova pagina Mindful Safety:**

- formazione su salute e sicurezza sul lavoro, a norma dell'Accordo Stato-Regioni del 17 aprile 2025 (G.U. n. 119 del 24/05/2025) e dell'art. 37 del D.Lgs. 81/2008, unita alla Mindfulness;
- si tiene in azienda o online, con rilascio dell'attestato ben visibile;
- riquadro "finanziabile", ripetuto anche nella pagina Aziende;
- FAQ.

**Nuova pagina Mindfulness nelle scuole:**

- studenti dai 6 ai 19 anni, dalla primaria al liceo, una lezione da 90 minuti per classe;
- il nome "Un Minuto per Me" è stato tolto ovunque, su richiesta.

**Home:**

- "Chi sono" spostato più in alto;
- hero con solo il logo-immagine;
- foto dei papaveri ridotta su computer;
- riquadri Mindful Safety e Scuole aggiunti;
- la frase sull'abilitazione alla sicurezza sul lavoro è stata spostata da Certificazioni a "Chi sono".

**Tecnica:**

- pulizia del CSS (68 regole inutili tolte, verificate con il confronto pixel per pixel di 43 screenshot);
- immagine della home più leggera (srcset 800/1280);
- WhatsApp con messaggio diverso per ogni pagina;
- menu in Montserrat.

**Video della meditazione:** comprimerlo ancora avrebbe peggiorato la qualità, quindi è stato lasciato com'è.

**Articolo "L'amore si allena"** (18/11/2026, /blog/amore-si-allena-metta/):

- è sulla metta, con un rituale di famiglia;
- i font Fredoka e Nunito sono stati introdotti per tutti gli articoli;
- in fondo c'è il riquadro con i due diari Amazon, senza l'invito ai corsi.

**Recensione:** creato il link breve /recensione.

**Newsletter:**

- prima newsletter inviata il 05/12/2026, "L'amore si allena, un passo alla volta";
- è stata creata la skill/plugin newsletter, che contiene la procedura completa (vedi sotto).

**Gli altri articoli del blog:**

- "MBSR, la Mindfulness che ridisegna il cervello" (23/02/2026), con l'ancora `#la-mia-esperienza`;
- "Svegliarsi dal pilota automatico" (07/09/2026).

## 7. Newsletter (riassunto della procedura)

La procedura completa è nella skill `newsletter`, da reinstallare nel nuovo account. Se non è disponibile, queste sono le regole.

**Cadenza:** circa mensile. La prossima cade intorno a inizio gennaio 2027.

**Destinatari:** bozza in Gmail con Silvia in "A" e tutti gli iscritti in Ccn. **Mai inviare.**

**Iscritti:**

- vanno riletti dal foglio ogni volta, schede "newsletter" e "old";
- si tolgono gli indirizzi di prova, i doppioni, gli altri indirizzi di Silvia e chi ha risposto STOP (l'elenco preciso degli indirizzi da togliere è nella skill `newsletter`, o si chiede a Marco: *[tolto qui: repository pubblico]*);
- c'è un iscritto con un refuso nel dominio (".comm" invece di ".com") che va corretto;
- l'indirizzo Gmail di Marco è un iscritto vero e resta.

**Grafica** in stile "mail di benvenuto":

- sfondo `#f5f7f6`, riquadro bianco largo 620 px, Arial, verde `#2f6f5e`, riquadri `#eaf3ef`;
- logo `https://silviagenevro.it/assets/img/logo-simbolo.png`;
- pulsanti con bordo verde (non pieni);
- firma e piè di pagina con la disiscrizione "rispondi STOP".

**Limite del connettore Gmail:**

- create_draft e update_draft tolgono le immagini esterne e gli sfondi colorati;
- le immagini inline (`cid:attN` con `inline:true`) sono supportate;
- in alternativa c'è la pagina artefatto con il pulsante "Copia la newsletter": Silvia apre la bozza, preme Ctrl+A e poi Ctrl+V;
- Marco non vuole soluzioni con Apps Script per la newsletter.

**Artefatti esistenti nel vecchio account** (potrebbero non essere accessibili dal nuovo):

- modello: https://claude.ai/artifact/A1qQCEqWFj1tWkC7GwDwoH
- esempio di dicembre: https://claude.ai/artifact/23e1fKMYhe9JTNk1SVBXEH

**Oggetto:** 4–7 parole, sotto i 40–50 caratteri, sobrio. Va sempre aggiunto il preheader.

## 8. Cose in sospeso

**Da Silvia:**

- dati sulla storicità (anni di attività, numeri);
- formati per le aziende (ore, partecipanti, fondi);
- date e FAQ dei percorsi MBSR (ora c'è scritto "In programmazione, scrivimi per i dettagli");
- file originale del video della meditazione;
- foto dei papaveri ad alta risoluzione.

**Testi scritti da Claude, ancora da confermare con Silvia:**

- Mindset;
- Workshop;
- "Parliamone" in Sessioni;
- alcune righe nella pagina ADHD;
- esempi in Mindful Safety;
- la frase "Ogni età ha il suo percorso…" nella pagina Scuole.

**Per Marco:**

- richiedere l'indicizzazione in Search Console di /scuole/, /soft-skills/, /mindful-safety/, /adhd/ e degli articoli nuovi;
- verificare che blog.silviagenevro.it punti a Netlify, così funzionano i redirect del vecchio blog.

**Idee proposte e non ancora fatte:**

- articoli per il blog sulla base di fonti autorevoli;
- percorsi MBSR con date nelle newsletter;
- diari Metta come regalo nelle ricorrenze.

## 9. Testo da incollare al nuovo Claude (istruzioni personali / progetto)

> Sono Marco Fernicola: chiamami Marco, tu sei Jean Cloud. Lavoriamo sul sito di Silvia Genevro (silviagenevro.it), repository GitHub `marcofernicola86-arch/silviagenevro-site`, Eleventy 2 pubblicato da Netlify a ogni push su `main`. Leggi prima `CLAUDE.md` e `PASSAGGIO-CONSEGNE.md` nella radice del repository. Regole: lavora su un ramo, mostrami gli screenshot (telefono e computer) e pubblica su `main` solo quando scrivo "pubblica". Dopo, verifica il sito vero e segnala le pagine a Bing con IndexNow. Non inventare dati, non cambiare le parole di Silvia, segnala ogni testo scritto da te. Newsletter: solo bozza in Gmail con gli iscritti in Ccn, mai inviare. Tono diretto, niente liste se non servono, pensiero laterale. Detto spesso a voce.
