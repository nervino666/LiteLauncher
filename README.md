# LiteLauncher

[![Download](https://img.shields.io/github/downloads/nervino666/LiteLauncher/total?label=Download&color=orange)](https://github.com/nervino666/LiteLauncher/releases)
[![Ultima versione](https://img.shields.io/github/v/release/nervino666/LiteLauncher?label=Versione)](https://github.com/nervino666/LiteLauncher/releases/latest)
[![Licenza](https://img.shields.io/github/license/nervino666/LiteLauncher?label=Licenza)](LICENSE)

Launcher leggero per **box Android TV** (Android 7 e successivi), con radio e TV integrate.

- Home con le app preferite, pagina con tutte le app, app nascoste, App recenti (chiudi un'app alla volta o tutte insieme)
- In alto Wi-Fi, rete LAN e memoria esterna; pulsante **Espelli** per togliere in sicurezza chiavetta USB e micro SD
- Libera RAM, Modalità TV, volume e spegnimento dal telecomando
- Tieni premuto OK (o MENU) su un'app: menu a griglia per spostarla, toglierla dalla Home, nasconderla, disinstallarla…; la scelta si conferma con OK
- Menu **Info**: aggiornamenti, manuali d'uso di LiteLauncher, Radio e TV (si leggono anche senza internet), autore e licenza
- Temi e sfondi con anteprime (anche due paesaggi nuragici e un'immagine personale); i pulsanti selezionati hanno un'aura luminosa
- **Radio**: radio italiane per genere prese dall'elenco pubblico [Radio Browser](https://www.radio-browser.info), preferiti ⭐, ricerca 🔍, equalizzatore, effetti luce e VU meter, musica da chiavetta USB / micro SD
- **TV**: canali in streaming da una lista M3U; di serie i canali italiani gratuiti e in chiaro raccolti da [iptv-org](https://github.com/iptv-org/iptv)

## TV

Dalla Home premi **TV**: a sinistra l'elenco dei canali, a destra l'anteprima del canale in onda.

- La lista predefinita è quella pubblica dei **canali italiani gratuiti e in chiaro** di iptv-org (Rai, Mediaset, La7, emittenti locali…). Si riscarica da sola ogni 12 ore.
- In **⚙** (riquadri a griglia) puoi aggiornare la lista, usarne un'altra (indirizzo di una lista M3U) o tornare a quella predefinita.
- Gruppi a griglia con icone (Notizie, Sport, Bambini, Musica…), ricerca 🔍 con una tastiera da telecomando (tasti tondi e trasparenti, simboli e accenti) che filtra mentre scrivi, e preferiti ⭐.
- **Equalizzatore** (pulsante con l'icona del mixer) a 5 bande con preset per la TV: Dialoghi chiari, Film, Sport, Notiziari, Musica e concerti, Notte (bassi ridotti), Bassi potenziati, Personale. Il volume resta uguale anche con l'equalizzatore acceso.
- **Guida TV (EPG)**: per i canali nazionali principali (Rai, Mediaset, La7, Nove, Real Time…) sotto il nome compare il programma in onda; nella barra in basso orario, avanzamento e programma dopo. Dati gratuiti di [epgshare01](https://epgshare01.online), aggiornati ogni 12 ore; in ⚙ si può usare un'altra guida XMLTV.
- **Sottotitoli** (⚙ → Sottotitoli): spenti o accesi, sui canali che li trasmettono (per esempio alcuni canali Pluto TV e CG Entertainment); scelta della lingua e **Aspetto** (ombra, grandezza, carattere) con anteprima, confermato con OK. Il tasto sottotitoli del telecomando li accende e li spegne.
- **Zoom video** (⚙ → Zoom video): Originale, 110%, 125%, 133% o Riempi lo schermo, con anteprima dal vivo sul video; si conferma con OK.
- All'apertura riparte l'ultimo canale guardato; se la Radio suona, si ferma.

| Telecomando | Cosa fa |
|---|---|
| **OK** sull'elenco | Guarda il canale (di nuovo OK: schermo intero) |
| **◀** sull'elenco | Va ai pulsanti Tutti, Cerca, ⚙, Home |
| **▲** o **CH+** sul video | Canale successivo |
| **▼** o **CH−** sul video | Canale precedente |
| **◀ ▶** sul video | Volume della TV (in basso: nome, segnale dello streaming e volume) |
| **OK** o **Indietro** sul video | Riapre l'elenco |
| **Tasti numerici** | Vanno al canale con quel numero |
| **MENU** o tieni premuto **OK** su un canale | Aggiunge o toglie dai preferiti ⭐ |
| **▶** sull'elenco (o **GUIDE**) | Guida TV del canale (OK su un programma: descrizione) |

Alcuni canali possono essere spenti o non disponibili in certi momenti: compare «Canale non disponibile ora» e si passa a un altro con ▲ ▼.

## Schermate

| Home | Tutte le app |
|---|---|
| ![Home](screenshots/01-home.png) | ![Tutte le app](screenshots/02-tutte-le-app.png) |
| **Radio** | **Radio in onda** |
| ![Radio](screenshots/03-radio.png) | ![Radio in onda](screenshots/04-radio-in-onda.png) |
| **TV: elenco dei canali** | **TV a schermo intero** |
| ![TV](screenshots/05-tv.png) | ![TV a schermo intero](screenshots/06-tv-schermo-intero.png) |
| **TV: impostazioni** | **TV: aspetto dei sottotitoli** |
| ![TV: impostazioni](screenshots/07-tv-impostazioni.png) | ![Aspetto dei sottotitoli](screenshots/08-sottotitoli-aspetto.png) |
| **Radio: impostazioni** | **Menu di un'app (tieni premuto OK)** |
| ![Radio: impostazioni](screenshots/09-radio-impostazioni.png) | ![Menu di un'app](screenshots/10-menu-app.png) |
| **Tema del launcher** | **Scegli lo sfondo** |
| ![Tema](screenshots/11-tema.png) | ![Sfondi](screenshots/12-sfondi.png) |
| **App recenti** | **Menu Info** |
| ![App recenti](screenshots/13-app-recenti.png) | ![Menu Info](screenshots/14-info.png) |
| **Manuali d'uso dentro l'app** | |
| ![Manuale della TV](screenshots/15-manuale-tv.png) | |

## Installazione

1. Scarica `LiteLauncher-x.xx.apk` dall'ultima versione in **[Releases](https://github.com/nervino666/LiteLauncher/releases/latest)**.
2. Aprilo sul box e consenti l'installazione da questa fonte quando Android lo chiede.
3. Premi il tasto Home e scegli LiteLauncher come Home predefinita.

## Aggiornamenti

L'app controlla da sola, una volta al giorno, se qui c'è una versione nuova (oppure dalla Home: **Info** → *Controlla aggiornamenti dell'app*): la scarica e chiede di installarla.

## Note legali

- LiteLauncher è un'app gratuita e non commerciale. Viene fornita **"così com'è", senza alcuna garanzia**: l'autore non risponde di danni o malfunzionamenti (vedi [LICENSE](LICENSE)).
- Alcune funzioni (Libera RAM, Modalità TV, barra del volume nascosta) usano i permessi di root del box, se ci sono: usale sapendo che modificano impostazioni di sistema.
- La Radio non trasmette né registra le radio: apre gli indirizzi pubblici degli stream indicati da [Radio Browser](https://www.radio-browser.info).
- La TV non trasmette né registra i canali: apre gli indirizzi pubblici della lista scelta. LiteLauncher non fornisce liste a pagamento: se usi un'altra lista, usa solo canali che hai il diritto di guardare.
- Nomi, marchi e loghi delle radio, dei canali e delle app appartengono ai rispettivi proprietari. LiteLauncher **non è affiliato** a loro né approvato da essi. Se sei il titolare di un marchio e vuoi che venga tolto, apri una segnalazione in [Issues](https://github.com/nervino666/LiteLauncher/issues).
- L'app non raccoglie dati personali.

## Contributor

| | Chi | Cosa ha fatto |
|:---:|---|---|
| 🎧 | **[Nervino666](https://github.com/nervino666)** | Idea, progetto, scelte e prove sul box TV H96 PRO+ |
| 🤖 | **Claude** ([Anthropic](https://www.anthropic.com)) | Scrittura del codice, del manuale e delle pagine, con Claude Code |

---

Autore: **Nervino666** · Licenza: **[Apache 2.0](LICENSE)** · Download: [![Download](https://img.shields.io/github/downloads/nervino666/LiteLauncher/total?label=&color=orange)](https://github.com/nervino666/LiteLauncher/releases)
