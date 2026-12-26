# Synthwave Pro

[English](README.md) • [Italiano](README_it.md)

A retrowave theme for Obsidian, tuned for long hours at the screen: deep indigo backgrounds, warm off-white text and neon only where it helps you find things.

![Synthwave Pro](screenshots/cover.png)

## Highlights

- **8 palettes**, each in dark and light: Synthwave, Outrun, Miami, Tokyo Night, Soft Reading and Catppuccin Frappé, Macchiato and Mocha (Latte in light mode).
- **Three text styles**: Classic (monospace headings), Clean (no monospace headings) and Terminal, where every line of a note sits on a fixed monospace grid.
- **Compact headings**: text-size headings with a colored band, if you prefer dense notes.
- **Table header styles**: tinted band, labels with neon line or dashed terminal, with optional zebra rows and a choice of colors.
- **5 callout styles** and about **50 custom checkbox states** with Lucide icons.
- **Retro effects** (neon glow, retro grid, CRT scanlines), all off by default.
- **Everything is a setting** in [Style Settings](https://github.com/community-archive/obsidian-style-settings). No remote fonts or images: the theme works offline.

## Philosophy

- **Never pure black, never pure white.** Deep indigo background, warm off-white text.
- **Neon used sparingly.** Accents go to headings, links, focus and syntax highlighting. Body text stays calm, with WCAG AA contrast.
- **Effects are opt-in.** Nothing blinks or glows unless you turn it on.
- **Built for programmers.** Monospace headings, optional `#` prefixes, code blocks with a neon edge, a monospace status bar.

## Installation

Open Settings → Appearance → Themes → **Manage**, search for **Synthwave Pro**, then click **Install and use**.

To get the look in the screenshots, also install the [fonts](#fonts). To change palette, fonts and styles, you need the [Style Settings plugin](#customizing-with-style-settings).

Manual install: copy `manifest.json` and `theme.css` into `<vault>/.obsidian/themes/Synthwave Pro/`, then pick the theme in Settings → Appearance.

**Requirements:** Obsidian 1.13 or newer (callout colors changed format in 1.13). The theme uses `color-mix()`, which needs a recent Obsidian installer (Chromium 111 or newer). If colors look wrong, download the latest installer from obsidian.md.

### Fonts

The theme doesn't include or download any fonts: it uses the ones installed on your computer. Both of these are free:

| Font | Used for | Download |
|---|---|---|
| **JetBrains Mono** | Headings, code, status bar and all text in the Terminal style | [jetbrains.com/lp/mono](https://www.jetbrains.com/lp/mono/) |
| **Inter** | Body text and interface | [rsms.me/inter](https://rsms.me/inter/) |

Download the fonts, install them on your system, then restart Obsidian. Without them, the theme uses similar fonts already on your computer.

To use other fonts, change **Text font** and **Monospace font** in Style Settings → Typography.

## Customizing with Style Settings

The theme works on its own, but its options appear only with the free [Style Settings](https://github.com/community-archive/obsidian-style-settings) plugin:

1. Open Settings → **Community plugins**. If asked, click **Turn on community plugins**.
2. Click **Browse**, search for **Style Settings**, then click **Install** and **Enable**.
3. Open Settings → **Style Settings** → **Synthwave Pro**. Changes apply right away.

| Section | Options |
|---|---|
| **Palette** | Synthwave (default) · Outrun · Miami · Tokyo Night · Soft Reading · Catppuccin Frappé, Macchiato, Mocha (Latte in light mode) · background depth (Deep · Medium · Soft) |
| **Typography** | Text style: Classic (monospace headings), Clean or Terminal (all monospace on a fixed line grid) · text and monospace fonts · line height · bold weight · readable line width |
| **Headings** | Large or Compact (text size, bold, colored, with a background band) · `#` before headings · heading size · size step between levels · line height · space above · weight · band color and intensity |
| **Tables** | Header style (Tinted band · Labels with neon line · Dashed terminal) · color (style default, accents 1-4, custom) · band intensity · alternating header columns · zebra rows |
| **Images** | Dim images in dark mode · brightness |
| **Effects** | Neon glow · retro grid · CRT scanlines (all off by default) |
| **Callouts** | Style (Thin border · Flat · Left bar · Neon · Dashed monospace) · palette colors · title · hide icons · corner radius · background intensity |
| **Advanced** | Override Obsidian's font size · custom colors on top of the palette (accents, backgrounds, text, headings, links, tags, highlight) |

Options that have no effect with your current choices are hidden from the panel.

### Recipes

- **Long coding sessions:** `Tokyo Night` or `Soft Reading`, glow off, depth Medium.
- **Long reading:** `Soft Reading`, line height 1.7, text style Clean.
- **Terminal notebook:** text style Terminal, Compact headings, table style Dashed terminal.
- **Full retrowave:** `Synthwave` with grid and glow on (mind the headache after an hour).

## Use the palettes with another theme

If you want these colors but prefer to keep your current theme, use a CSS snippet. Each file has one palette, in dark and light, and doesn't need Synthwave Pro or Style Settings.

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

1. Open a snippet from the table and click **Download raw file**.
2. In Obsidian, open Settings → Appearance → **CSS snippets**, click the folder icon and move the file there.
3. Click the reload icon, then turn the snippet on. Use one palette at a time.

The snippets change colors only, not fonts, callout styles or checkboxes. Parts of a theme that use their own fixed colors stay as they are. While a snippet is on, it also overrides the colors you set for that theme in Style Settings. To adjust a palette, edit the color values at the top of the file.

## Gallery

### Palettes

![The eight palettes in dark mode and four of them in light mode](screenshots/palettes.png)

### Light mode

![A note with the Synthwave palette in light mode](screenshots/light.png)

### Terminal text style

Text style Terminal, Compact headings, Dashed terminal tables and Dashed monospace callouts.

![A note in the Terminal text style, with every line on a monospace grid](screenshots/terminal.png)

### Tables

![The table header styles in the Classic and Terminal text styles](screenshots/tables.png)

### Callouts

![The five callout styles, plus one with colors from the palette](screenshots/callouts.png)

### Checkboxes

![All the custom checkbox states with their markers](screenshots/checkboxes.png)

## Upgrading

- **From 1.2.x:** tables now get the Tinted band header by default. Pick another style, or a different color, in Style Settings → Tables.
- **From 1.0.x:** the old "Monospace headings" switch is now **Typography → Text style**. Classic (the default) keeps monospace headings. If you had turned monospace headings off, choose **Clean**.

## Callouts & checkboxes preview

> The blocks below render with full styling **only inside Obsidian**. GitHub renders a subset of callouts (NOTE / TIP / IMPORTANT / WARNING / CAUTION) and shows custom task markers as plain checkboxes.

### Callouts

> [!NOTE] Standard note
> Default block. Useful for general info that doesn't need extra emphasis.
> Syntax: `> [!NOTE]`

> [!TIP] Useful tip
> Use callouts to organize notes visually. They can be nested.
> Syntax: `> [!TIP]`

> [!IMPORTANT] Important
> Crucial information for understanding what follows.
> Syntax: `> [!IMPORTANT]`

> [!WARNING] Warning
> Pay attention — this could cause confusion if ignored.
> Syntax: `> [!WARNING]`

> [!CAUTION] Caution
> Proceed carefully. A mistake here may cause data loss or major errors.
> Syntax: `> [!CAUTION]`

> [!ABSTRACT] Summary
> Ideal for executive summaries. `[!SUMMARY]` is an alias.
> Syntax: `> [!ABSTRACT]` or `> [!SUMMARY]`

> [!INFO] Info
> Technical details or supporting data.
> Syntax: `> [!INFO]`

> [!QUOTE] Quote
> "The best way to predict the future is to create it."
> Syntax: `> [!QUOTE]`

> [!SUCCESS] Success
> A process completed correctly or a hypothesis was verified.
> Syntax: `> [!SUCCESS]`

> [!QUESTION] Question
> Highlights an open question.
> Syntax: `> [!QUESTION]`

> [!FAILURE] Failure
> Something didn't work as expected, or a test failed.
> Syntax: `> [!FAILURE]`

> [!DANGER] Danger
> High risk. Use only for critical warnings.
> Syntax: `> [!DANGER]`

> [!BUG] Bug
> Track known software bugs in your notes.
> Syntax: `> [!BUG]`

> [!EXAMPLE] Example
> 1. Start with `> [!TYPE]`
> 2. Add content on the following lines.
> Syntax: `> [!EXAMPLE]`

#### Collapsible callout

Add a `-` after the type to collapse it by default.

> [!TIP]- Click to expand
> Hidden until clicked. Good for long details or exercise solutions.
> Syntax: `> [!TIP]-`

### Custom checkboxes

#### Base states
- [ ] To-do (default) `[ ]`
- [x] Completed `[x]`
- [X] Completed (uppercase) `[X]`
- [-] Cancelled / N/A `[-]`

#### Priority & urgency
- [!] **URGENT** — immediate action `[!]`
- [>] Delegated to someone else `[>]`
- [<] Postponed / scheduled `[<]`
- [/] In progress `[/]`

#### Ideas & creativity
- [*] Brilliant idea / favorite `[*]`
- [l] Insight / lightbulb `[l]`
- [B] Brainstorming `[B]`
- [Y] Reflection / thought `[Y]`

#### Doubts & verification
- [?] Open question `[?]`
- [w] To review `[w]`
- [V] Verified `[V]`

#### Development & tech
- [b] Bug to fix `[b]`
- [f] Feature request / flag `[f]`
- [k] Key / password / critical `[k]`
- [S] Secure / locked `[S]`
- [c] Cloud / sync `[c]`

#### Time & organization
- [t] Target / goal `[t]`
- [D] Deadline / date `[D]`
- [O] Estimated time `[O]`
- [z] Snoozed `[z]`
- [R] To refresh `[R]`

#### Communication & info
- [i] General info `[i]`
- [n] Numeric note `[n]`
- [Q] Open discussion `[Q]`
- [u] User involved `[u]`
- [m] Place / map `[m]`

#### Misc
- [p] Pin / pinned `[p]`
- [d] To delete / trash `[d]`
- [C] Recycle / review `[C]`
- [E] External link / web `[E]`
- [F] Hot / trending `[F]`
- [H] Home / main `[H]`
- [J] Celebration `[J]`
- [K] Tool `[K]`
- [L] Reading / study `[L]`
- [M] Finance / cost `[M]`
- [N] Quick note `[N]`
- [P] Pin (variant) `[P]`
- [T] Ticket / support `[T]`
- [U] High priority (up) `[U]`
- [W] Manual work `[W]`
- [a] Audio / recorded `[a]`
- [e] Email to send `[e]`
- [s] Saved / bookmark `[s]`

## Author

**Ing. Roberto Bissanti** — aerospace engineer working on renewable energy innovation (vertical-axis wind turbines, small wind systems, shape-memory alloys), based in Palermo, Sicily. Also a software developer for the cases the spreadsheet can't reach.

Mac user since 1989 — old enough to remember when "dark mode" meant the screen was off. The eyes are no longer twenty, hence Synthwave Pro.

- 📬 [roberto.bissanti@gmail.com](mailto:roberto.bissanti@gmail.com)
- 💼 [LinkedIn](https://www.linkedin.com/in/roberto-bissanti/)
- 🐙 [GitHub @robertobissanti](https://github.com/robertobissanti)

Issues, ideas and PRs are welcome on [github.com/robertobissanti/obsidian-synthwave-pro](https://github.com/robertobissanti/obsidian-synthwave-pro).

## License

[MIT](LICENSE) — use, fork, modify.

### Credits

- Visual inspiration: [Obsidian SynthWave](https://github.com/marcoluzi/obsidian-synthwave) by [Marco Luzi](https://github.com/marcoluzi).
- The Catppuccin palettes use the official colors of [Catppuccin](https://github.com/catppuccin/catppuccin) (MIT License, © 2021 Catppuccin).
- Terminal text style: line-grid technique from [Stéphan Zych](https://stephan.zych.be/blog/terminal-style-site-lit-eleventy/).

### Third-party assets

- **[Lucide](https://lucide.dev)** icons (ISC License) — used for custom checkbox glyphs.

## Changelog

### 1.3.5

- New [palette snippets](#use-the-palettes-with-another-theme): use the Synthwave Pro colors on top of another theme.
- On mobile, the active row in the sidebar's panel switcher (Files, Search and so on) no longer has a square background behind the rounded one.

### 1.3.4

- Checkbox icons are easier to read: dark on light colors, white on dark ones. This works with every palette and with custom colors.
- Markers without their own icon show a check in Live Preview too.

### 1.3.3

- Custom checkboxes show their color and icon in reading view too, not only in Live Preview.

### 1.3.2

- Custom checkboxes show a color for each state again, instead of all using the main accent.
- Links have only the dashed underline, without Obsidian's solid one on top.
- With **Callouts → Colors from palette** on, icons take the palette color too.

### 1.3.1

- The *Tinted band* table header now covers every column. If you liked the band on every other column, turn on **Style Settings → Tables → Alternating header columns**.
- In the Terminal text style, the *Tinted band* header now has its top border.
- Clearer descriptions in Style Settings.
- New cover and more screenshots.

### 1.3.0

- New **Style Settings → Tables** section:
  - **Header style**: *Tinted band* (default), *Labels with neon line* or *Dashed terminal*.
  - **Color**: each style's default, one of the four palette accents, or a custom color.
  - **Band intensity** for the tinted band, and **Zebra rows** for every style.
- The Dataview result count in table headers is restyled to match: a badge, `· 7` or `[7]`.
- In the Terminal text style, table borders are drawn without adding height, so the line grid stays aligned.
- New cover and gallery screenshots.
