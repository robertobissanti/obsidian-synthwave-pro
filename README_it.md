# Synthwave Pro

[English](README.md) • [Italiano](README_it.md)

Un tema retrowave per Obsidian, pensato per chi passa molte ore davanti allo schermo: sfondi indaco profondo, testo bianco caldo e neon solo dove serve a orientarsi.

![Synthwave Pro](screenshots/cover.png)

## In breve

- **8 palette**, tutte in versione scura e chiara: Synthwave, Outrun, Miami, Tokyo Night, Soft Reading e Catppuccin Frappé, Macchiato e Mocha (Latte in modalità chiara).
- **Tre stili di testo**: Classic (titoli monospace), Clean (niente titoli monospace) e Terminal, dove ogni riga della nota sta su una griglia monospace fissa.
- **Titoli compatti**: titoli grandi quanto il testo, con una banda colorata, per chi preferisce note dense.
- **Stili per le intestazioni delle tabelle**: banda colorata, linea neon o terminale tratteggiato, con righe alternate e colore a scelta.
- **5 stili di callout** e circa **50 stati di checkbox** personalizzati con icone Lucide.
- **Effetti retrò** (bagliore neon, griglia retrò, scanline CRT), tutti spenti di default.
- **Tutto si regola** da [Style Settings](https://github.com/community-archive/obsidian-style-settings). Nessun font remoto e nessuna immagine remota: il tema funziona anche offline.

## Filosofia

- **Mai nero puro, mai bianco puro.** Sfondo indaco profondo, testo bianco caldo.
- **Neon con parsimonia.** Gli accenti vanno a titoli, link, focus ed evidenziazione del codice. Il testo resta calmo, con contrasto WCAG AA.
- **Gli effetti si accendono solo se vuoi.** Niente lampeggia o brilla finché non lo attivi.
- **Pensato per chi programma.** Titoli monospace, prefissi `#` facoltativi, blocchi di codice con bordo neon, barra di stato in monospace.

## Installazione

Apri Settings → Appearance → Themes → **Manage**, cerca **Synthwave Pro**, poi fai clic su **Install and use**.

Per avere lo stesso aspetto delle schermate, installa anche i [font](#font). Per cambiare palette, font e stili serve il [plugin Style Settings](#personalizzare-con-style-settings).

Installazione manuale: copia `manifest.json` e `theme.css` in `<vault>/.obsidian/themes/Synthwave Pro/`, poi scegli il tema in Settings → Appearance.

**Requisiti:** Obsidian 1.13 o successivo (dalla 1.13 i colori dei callout hanno un formato diverso). Il tema usa `color-mix()`, che richiede un installer di Obsidian recente (Chromium 111 o successivo). Se i colori sembrano sbagliati, scarica l'ultimo installer da obsidian.md.

### Font

Il tema non include e non scarica font: usa quelli installati sul computer. Questi due sono gratuiti:

| Font | Dove si usa | Download |
|---|---|---|
| **JetBrains Mono** | Titoli, codice, barra di stato e tutto il testo nello stile Terminal | [jetbrains.com/lp/mono](https://www.jetbrains.com/lp/mono/) |
| **Inter** | Testo e interfaccia | [rsms.me/inter](https://rsms.me/inter/) |

Scarica i font, installali nel sistema e riavvia Obsidian. Se mancano, il tema usa font simili già presenti sul computer.

Per usare altri font, cambia **Text font** e **Monospace font** in Style Settings → Typography.

## Personalizzare con Style Settings

Il tema funziona anche da solo, ma le sue opzioni compaiono solo con il plugin gratuito [Style Settings](https://github.com/community-archive/obsidian-style-settings):

1. Apri Settings → **Community plugins**. Se richiesto, fai clic su **Turn on community plugins**.
2. Fai clic su **Browse**, cerca **Style Settings**, poi fai clic su **Install** e su **Enable**.
3. Apri Settings → **Style Settings** → **Synthwave Pro**. Le modifiche si applicano subito.

| Sezione | Opzioni |
|---|---|
| **Palette** | Synthwave (default) · Outrun · Miami · Tokyo Night · Soft Reading · Catppuccin Frappé, Macchiato, Mocha (Latte in modalità chiara) · profondità dello sfondo (Deep · Medium · Soft) |
| **Typography** | Stile di testo: Classic (titoli monospace), Clean o Terminal (tutto monospace su una griglia di righe fissa) · font del testo e monospace · interlinea · peso del grassetto · larghezza di lettura |
| **Headings** | Large o Compact (grandi quanto il testo, in grassetto, colorati, con banda di sfondo) · `#` prima dei titoli · dimensione · scala tra i livelli · interlinea · spazio sopra · peso · colore e intensità della banda |
| **Tables** | Stile dell'intestazione (Tinted band · Labels with neon line · Dashed terminal) · colore (predefinito dello stile, accenti 1-4, personalizzato) · intensità della banda · colonne alternate nell'intestazione · righe alternate |
| **Images** | Attenuazione delle immagini in modalità scura · luminosità |
| **Effects** | Neon glow · retro grid · CRT scanlines (tutti spenti di default) |
| **Callouts** | Stile (Thin border · Flat · Left bar · Neon · Dashed monospace) · colori dalla palette · stile del titolo · icone nascoste · raggio degli angoli · intensità dello sfondo |
| **Advanced** | Dimensione del font indipendente da quella di Obsidian · colori personalizzati al posto di quelli della palette (accenti, sfondi, testo, titoli, link, tag, evidenziazione) |

Le opzioni che non hanno effetto con le scelte correnti vengono nascoste dal pannello.

### Ricette

- **Lunghe sessioni di codice:** `Tokyo Night` o `Soft Reading`, glow spento, profondità Medium.
- **Lettura prolungata:** `Soft Reading`, interlinea 1.7, stile di testo Clean.
- **Quaderno da terminale:** stile di testo Terminal, titoli Compact, tabelle Dashed terminal.
- **Retrowave al massimo:** `Synthwave` con griglia e glow accesi (occhio al mal di testa dopo un'ora).

## Usare le palette con un altro tema

Se vuoi questi colori ma preferisci tenere il tuo tema, usa uno snippet CSS. Ogni file contiene una palette, in versione scura e chiara, e non richiede né Synthwave Pro né Style Settings.

| Palette | Snippet |
|---|---|
| Synthwave | [synthwave-pro-synthwave.css](https://github.com/robertobissanti/obsidian-synthwave-pro/blob/main/snippets/synthwave-pro-synthwave.css) |
| Outrun | [synthwave-pro-outrun.css](https://github.com/robertobissanti/obsidian-synthwave-pro/blob/main/snippets/synthwave-pro-outrun.css) |
| Miami | [synthwave-pro-miami.css](https://github.com/robertobissanti/obsidian-synthwave-pro/blob/main/snippets/synthwave-pro-miami.css) |
| Tokyo Night | [synthwave-pro-tokyo-night.css](https://github.com/robertobissanti/obsidian-synthwave-pro/blob/main/snippets/synthwave-pro-tokyo-night.css) |
| Soft Reading | [synthwave-pro-soft-reading.css](https://github.com/robertobissanti/obsidian-synthwave-pro/blob/main/snippets/synthwave-pro-soft-reading.css) |
| Catppuccin Frappé | [synthwave-pro-catppuccin-frappe.css](https://github.com/robertobissanti/obsidian-synthwave-pro/blob/main/snippets/synthwave-pro-catppuccin-frappe.css) |
| Catppuccin Macchiato | [synthwave-pro-catppuccin-macchiato.css](https://github.com/robertobissanti/obsidian-synthwave-pro/blob/main/snippets/synthwave-pro-catppuccin-macchiato.css) |
| Catppuccin Mocha | [synthwave-pro-catppuccin-mocha.css](https://github.com/robertobissanti/obsidian-synthwave-pro/blob/main/snippets/synthwave-pro-catppuccin-mocha.css) |

1. Apri uno snippet dalla tabella e fai clic su **Download raw file**.
2. In Obsidian apri Settings → Appearance → **CSS snippets**, fai clic sull'icona della cartella e sposta lì il file.
3. Fai clic sull'icona di aggiornamento, poi attiva lo snippet. Usa una palette alla volta.

Gli snippet cambiano solo i colori, non i font, gli stili dei callout o i checkbox. Le parti di un tema che usano colori fissi propri restano come sono. Finché è attivo, lo snippet prevale anche sui colori impostati per quel tema in Style Settings. Per ritoccare una palette, modifica i valori dei colori all'inizio del file.

## Galleria

### Palette

![Le otto palette in modalità scura e quattro in modalità chiara](screenshots/palettes.png)

### Modalità chiara

![Una nota con la palette Synthwave in modalità chiara](screenshots/light.png)

### Stile di testo Terminal

Stile di testo Terminal, titoli Compact, tabelle Dashed terminal e callout Dashed monospace.

![Una nota con lo stile di testo Terminal, con ogni riga su una griglia monospace](screenshots/terminal.png)

### Tabelle

![Gli stili delle intestazioni con gli stili di testo Classic e Terminal](screenshots/tables.png)

### Callout

![I cinque stili di callout, più uno con i colori della palette](screenshots/callouts.png)

### Checkbox

![Tutti gli stati dei checkbox personalizzati con i rispettivi marker](screenshots/checkboxes.png)

## Aggiornare

- **Dalla 1.2.x:** le tabelle ora hanno di default l'intestazione Tinted band. Puoi scegliere un altro stile, o un altro colore, in Style Settings → Tables.
- **Dalla 1.0.x:** il vecchio interruttore "Monospace headings" ora è **Typography → Text style**. Classic (il default) mantiene i titoli monospace. Se avevi disattivato i titoli monospace, scegli **Clean**.

## Anteprima di callout e checkbox

> I blocchi seguenti vengono renderizzati con lo stile completo **solo in Obsidian**. GitHub renderizza un sottoinsieme dei callout (NOTE / TIP / IMPORTANT / WARNING / CAUTION) e mostra i marker personalizzati dei task come semplici checkbox.

### Callout

> [!NOTE] Nota standard
> Blocco predefinito. Utile per informazioni generali che non richiedono attenzione particolare.
> Sintassi: `> [!NOTE]`

> [!TIP] Consiglio utile
> Usa i callout per organizzare visivamente le tue note. Puoi annidarne uno dentro l'altro.
> Sintassi: `> [!TIP]`

> [!IMPORTANT] Importante
> Queste informazioni sono cruciali per comprendere il contesto successivo.
> Sintassi: `> [!IMPORTANT]`

> [!WARNING] Attenzione
> Fai attenzione a questo dettaglio. Potrebbe causare confusione se ignorato.
> Sintassi: `> [!WARNING]`

> [!CAUTION] Cautela
> Procedi con estrema cautela. Un'azione errata qui potrebbe portare a perdita di dati o errori gravi.
> Sintassi: `> [!CAUTION]`

> [!ABSTRACT] Riepilogo
> Ideale per i sommari. `[!SUMMARY]` è un alias.
> Sintassi: `> [!ABSTRACT]` o `> [!SUMMARY]`

> [!INFO] Informazioni
> Dettagli tecnici o dati aggiuntivi.
> Sintassi: `> [!INFO]`

> [!QUOTE] Citazione
> "Il miglior modo per predire il futuro è crearlo."
> Sintassi: `> [!QUOTE]`

> [!SUCCESS] Operazione riuscita
> Un processo è stato completato con successo o un'ipotesi verificata.
> Sintassi: `> [!SUCCESS]`

> [!QUESTION] Domanda
> Domanda aperta evidenziata come tale.
> Sintassi: `> [!QUESTION]`

> [!FAILURE] Errore
> Qualcosa non ha funzionato come previsto o un test è fallito.
> Sintassi: `> [!FAILURE]`

> [!DANGER] Pericolo
> Rischio elevato. Usa questo blocco solo per avvertimenti critici.
> Sintassi: `> [!DANGER]`

> [!BUG] Bug segnalato
> Per tracciare errori noti nel codice o nel software.
> Sintassi: `> [!BUG]`

> [!EXAMPLE] Esempio pratico
> 1. Inizia con `> [!TIPO]`
> 2. Aggiungi il testo nelle righe successive.
> Sintassi: `> [!EXAMPLE]`

#### Callout richiudibile

Aggiungi un `-` dopo il tipo per mostrare il blocco chiuso di default.

> [!TIP]- Clicca per espandere
> Contenuto nascosto finché non clicchi sul titolo.
> Sintassi: `> [!TIP]-`

### Checkbox personalizzati

#### Stati base
- [ ] Task da fare (default) `[ ]`
- [x] Task completato `[x]`
- [X] Task completato (maiuscolo) `[X]`
- [-] Task annullato / N/A `[-]`

#### Priorità e urgenza
- [!] **URGENTE** — azione immediata `[!]`
- [>] Task delegato `[>]`
- [<] Task rimandato / schedulato `[<]`
- [/] In corso di svolgimento `[/]`

#### Idee e creatività
- [*] Idea brillante / preferito `[*]`
- [l] Insight / lampadina `[l]`
- [B] Brainstorming `[B]`
- [Y] Riflessione / pensiero `[Y]`

#### Dubbi e verifiche
- [?] Dubbio da chiarire `[?]`
- [w] Da revisionare `[w]`
- [V] Verificato `[V]`

#### Sviluppo e tecnica
- [b] Bug da risolvere `[b]`
- [f] Feature richiesta / bandiera `[f]`
- [k] Chiave / password / critico `[k]`
- [S] Sicuro / bloccato `[S]`
- [c] Cloud / sync `[c]`

#### Organizzazione e tempo
- [t] Target / obiettivo `[t]`
- [D] Scadenza / data `[D]`
- [O] Tempo stimato `[O]`
- [z] In pausa / snooze `[z]`
- [R] Da aggiornare / refresh `[R]`

#### Comunicazione e info
- [i] Informazione generale `[i]`
- [n] Nota numerica `[n]`
- [Q] Discussione aperta `[Q]`
- [u] Utente coinvolto `[u]`
- [m] Luogo / mappa `[m]`

#### Vari
- [p] Pin / fisso `[p]`
- [d] Da eliminare / cestino `[d]`
- [C] Da riciclare / rivedere `[C]`
- [E] Link esterno / web `[E]`
- [F] Hot / trending `[F]`
- [H] Home / principale `[H]`
- [J] Festeggiamento `[J]`
- [K] Strumento `[K]`
- [L] Lettura / studio `[L]`
- [M] Finanza / costo `[M]`
- [N] Nota rapida `[N]`
- [P] Puntina (variante) `[P]`
- [T] Ticket / supporto `[T]`
- [U] Priorità alta (up) `[U]`
- [W] Lavoro manuale `[W]`
- [a] Audio / registrato `[a]`
- [e] Email da inviare `[e]`
- [s] Salvato / bookmark `[s]`

## Autore

**Ing. Roberto Bissanti** — ingegneria aerospaziale applicata all'innovazione nelle energie rinnovabili (turbine eoliche ad asse verticale, mini-eolico, leghe a memoria di forma), con base a Palermo. Anche sviluppatore software, per i casi in cui il foglio di calcolo non basta più.

Utente Mac dal 1989 — abbastanza vecchio da ricordare quando "modalità scura" significava che lo schermo era spento. Gli occhi non hanno più vent'anni, da qui Synthwave Pro.

- 📬 [roberto.bissanti@gmail.com](mailto:roberto.bissanti@gmail.com)
- 💼 [LinkedIn](https://www.linkedin.com/in/roberto-bissanti/)
- 🐙 [GitHub @robertobissanti](https://github.com/robertobissanti)

Issue, idee e PR sono benvenute su [github.com/robertobissanti/obsidian-synthwave-pro](https://github.com/robertobissanti/obsidian-synthwave-pro).

## Licenza

[MIT](LICENSE) — usalo, modificalo, fanne un fork.

### Crediti

- Ispirazione visiva: [Obsidian SynthWave](https://github.com/marcoluzi/obsidian-synthwave) di [Marco Luzi](https://github.com/marcoluzi).
- Le palette Catppuccin usano i colori ufficiali di [Catppuccin](https://github.com/catppuccin/catppuccin) (licenza MIT, © 2021 Catppuccin).
- Stile di testo Terminal: tecnica della griglia di righe di [Stéphan Zych](https://stephan.zych.be/blog/terminal-style-site-lit-eleventy/).

### Asset di terze parti

- Icone **[Lucide](https://lucide.dev)** (licenza ISC) — usate per i glifi dei checkbox personalizzati.

## Novità delle versioni

### 1.3.5

- Nuovi [snippet delle palette](#usare-le-palette-con-un-altro-tema): usa i colori di Synthwave Pro sopra un altro tema.
- Su mobile, la riga attiva nel selettore dei pannelli della barra laterale (File, Cerca e così via) non ha più un riquadro squadrato dietro quello arrotondato.

### 1.3.4

- Le icone dei checkbox si leggono meglio: scure sui colori chiari, bianche su quelli scuri. Vale per tutte le palette e per i colori personalizzati.
- I marcatori senza un'icona propria mostrano la spunta anche in Live Preview.

### 1.3.3

- I checkbox personalizzati mostrano colore e icona anche in modalità lettura, non solo in Live Preview.

### 1.3.2

- I checkbox personalizzati hanno di nuovo un colore per ogni stato, invece di usare tutti l'accento principale.
- I link hanno solo la sottolineatura tratteggiata, senza quella continua di Obsidian.
- Con **Callouts → Colors from palette** attivo, anche le icone prendono il colore della palette.

### 1.3.1

- L'intestazione *Tinted band* delle tabelle ora copre tutte le colonne. Se preferivi la banda a colonne alterne, attiva **Style Settings → Tables → Alternating header columns**.
- Con lo stile di testo Terminal, l'intestazione *Tinted band* ora ha anche il bordo superiore.
- Descrizioni più chiare in Style Settings.
- Nuova copertina e più schermate.

### 1.3.0

- Nuova sezione **Style Settings → Tables**:
  - **Header style**: *Tinted band* (default), *Labels with neon line* o *Dashed terminal*.
  - **Color**: il colore predefinito dello stile, uno dei quattro accenti della palette o un colore personalizzato.
  - **Band intensity** per la banda colorata e **Zebra rows** per tutti gli stili.
- Il contatore dei risultati di Dataview nell'intestazione cambia aspetto con lo stile: badge, `· 7` oppure `[7]`.
- Con lo stile di testo Terminal le linee delle tabelle non aggiungono altezza, quindi la griglia delle righe resta allineata.
- Nuova copertina e nuove immagini della galleria.
