# Crew Mechanics Academy — Design System (Master)

> When building a page, check `pages/<page-name>.md` first. If it exists, its rules override this file. Otherwise follow this file.
> Token files: `tokens.css` (CSS custom properties, used by `index.html`) and `tokens.json` (W3C Design Tokens format).

**Product:** A referee mechanics tutorial site for high school basketball officials (IAABO / NFHS, 2-person and 3-person crews).
**Audience:** Adult officials, from first-year to veteran, plus mentors. Used at home to study and on a phone in the locker room before a game.
**Job of every page:** Show who is responsible for what, where each official stands, and what to watch, fast and without ambiguity.

Generated with the ui-ux-pro-max skill (`search.py "sports officiating training manual professional" --design-system`), then adjusted for this product. The raw generator output is kept in `generated-baseline.md`. Every change from it is listed under "Adjustments from the generator" below.

---

## UI style

**Vibrant & Block-based, adapted for a reference site.**

- Bold navy hero band at the top of every page, with the page title in tall condensed display type and a short whistle-red bar under it.
- Content lives in clear white blocks: crew cards, topic group cards, numbered step cards, duty cards, term cards, quiz cards.
- High contrast, flat colour, light shadows only. No gradients over content, no glass, no 3D.
- One referee-shirt stripe runs along the top of the header. It is the only decorative pattern.
- Motion is limited to colour changes on hover and focus (200 ms). No scroll animations.

---

## Color palette

### Light (default)

| Role | Name | Hex | Token |
|---|---|---|---|
| Primary / CTA | Whistle Red | `#C8102E` | `--accent` |
| Primary hover | Deep Whistle Red | `#A00D25` | `--accent-hover` |
| On primary | White | `#FFFFFF` | `--accent-ink` |
| Foreground / hero band | Court Navy | `#0E1B33` | `--ink`, `--navy` |
| Block headers | Bench Navy | `#1B2B4B` | `--navy-2` |
| Highlight | Championship Gold | `#F2B705` | `--gold` |
| Highlight background | Gold Wash | `#FDF3D0` | `--gold-soft` |
| Background | Gym Floor White | `#F6F7F9` | `--bg` |
| Card | White | `#FFFFFF` | `--surface` |
| Muted text | Slate | `#4A5568` | `--muted` |
| Muted background | Mist | `#EDF0F4` | `--soft` |
| Border | Line Grey | `#D5DAE1` | `--line` |
| Success / Ready | Ready Green | `#15803D` | `--ready` |
| Text on navy | White | `#FFFFFF` | `--on-navy` |
| Secondary text on navy | Steel | `#B9C3D6` | `--on-navy-muted` |

### Dark

| Role | Hex |
|---|---|
| Background | `#0B1220` |
| Card | `#141E31` |
| Foreground | `#EEF2F7` |
| Muted text | `#AAB6C8` |
| Border | `#2A3850` |
| Hero band / block headers | `#15213A` / `#1F3054` |
| Primary / CTA | `#FF4D5E` (text on it `#1A070A`) |
| Gold / Gold wash | `#F5C842` / `#2E2715` |
| Ready | `#4ADE80` |

Contrast checks (light): navy on white 17:1, slate on white 7.4:1, white on whistle red 6.3:1, navy on gold 9.6:1, ready green on its tint 4.9:1.

---

## Typography

| Role | Font | Use |
|---|---|---|
| Heading | **Bebas Neue** 400 | Page titles, step titles, card titles, official names (Lead, Trail, Referee). Display sizes only (24px and up). |
| Body | **Source Sans 3** 400 / 600 / 700 | Paragraphs, lists, buttons, topic names, table cells. |
| Data & small text | **Atkinson Hyperlegible** 400 / 700 | Every number, stat and small label: step numbers, crew numbers (2 / 3), official letters on chips, quiz markers, timeline times, status pills (Ready / In progress), table headers, breadcrumbs, figure captions, draft notes, diagram labels and player numbers, lightbox caption and hint. |

Atkinson Hyperlegible was designed by the Braille Institute so that look-alike characters (1/l/I, 0/O, 5/S, 6/8) are easy to tell apart. All numerals use `font-variant-numeric: tabular-nums lining-nums`.

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Atkinson+Hyperlegible:wght@400;700&family=Bebas+Neue&family=Source+Sans+3:ital,wght@0,400;0,600;0,700;1,400&display=swap">
```

### Type scale

| Token / element | Size | Line height |
|---|---|---|
| h1 | clamp(48px, 9vw, 84px) | 0.98 |
| h2 | clamp(32px, 5vw, 42px) | 0.98 |
| h3 | 26px | 0.98 |
| Lead paragraph (hero) | 21px | 1.5 |
| Body | 18px | 1.6 |
| Small text (Atkinson) | 14–15px, never below 13px | 1.55 |

Bebas Neue is all capitals by design, so it is used only for headings. Body text, buttons and labels are always sentence case.

---

## Spacing scale (4px base)

| Token | Value | Use |
|---|---|---|
| `--s1` | 4px | Tight gaps inside a line |
| `--s2` | 8px | Icon gaps, list item gaps |
| `--s3` | 12px | Inside small components |
| `--s4` | 16px | Card padding (mobile), gaps between cards |
| `--s5` | 24px | Card padding (desktop), grid gaps |
| `--s6` | 32px | Between figure and legend |
| `--s7` | 48px | Between page sections, hero padding |
| `--s8` | 64px | Large separations |
| `--s9` | 96px | Bottom of page |

Page column: max 1120px, side gutter at least 16px. Body text max 68 characters per line.

Radius: `--r-sm` 4px (chips' small parts, focus), `--r-md` 8px (buttons, chips, images), `--r-lg` 12px (cards).
Shadow: `--shadow-sm` `0 1px 2px rgba(14,27,51,.06)` for blocks; `--shadow-md` `0 4px 12px rgba(14,27,51,.10)` for the crew cards only.

---

## Buttons

```css
.btn {                      /* secondary */
  min-height: 48px; padding: 12px 24px;
  border: 2px solid var(--ink); border-radius: 8px;
  background: transparent; color: var(--ink);
  font: 700 16px/1.2 "Source Sans 3", sans-serif;
  transition: background-color .2s, color .2s;
}
.btn:hover { background: var(--ink); color: var(--bg); }

.btn.primary {              /* primary: one per view */
  background: var(--accent); border-color: var(--accent); color: var(--accent-ink);
}
.btn.primary:hover { background: var(--accent-hover); border-color: var(--accent-hover); }
```

- Labels say exactly where the button goes: "Next: Jump Ball", "All 2-Person topics", "Open 2-Person mechanics". No arrows or emoji in labels.
- Header "Switch to 3-Person" is a gold pill (`--gold` fill, navy text) so it is visible on the navy header.
- Touch targets are at least 44 × 44px. Focus: 3px gold outline plus a 6px navy halo.

## Cards

| Card | Spec |
|---|---|
| Base card | `--surface` fill, 1px `--line` border, 12px radius, `--shadow-sm`, padding 16–24px. |
| Crew card (home) | Photo 4:3, crew number in a whistle-red block (Atkinson 700, 72px) on the photo's bottom-left corner, title + red button, description. Hover: red 2px ring. |
| Topic group card (menu) | Bench-navy header with gold "Part n" and Bebas group name, 4px red rule, then topic rows (48px min height) with a status pill. Laid out in 3 balanced columns. |
| Step card | Bench-navy header with gold number block (64px square, Atkinson 700), title and description; 4px red rule; body holds figures, term cards, duty cards and points. |
| Term card | 6px navy top edge, Bebas title, body text. Grid of 220px+ columns. |
| Duty card | `--bg` fill inside step cards, role chip + Bebas role name, bullet list with red markers. |
| Board note (IAABO vs NFHS) | Gold wash fill, 6px gold left edge. |
| Draft notice | Gold wash fill, 6px gold left edge, Atkinson text. |
| Quiz card | Navy "Q" marker, question in Source Sans 700, "Show answer" / "Hide" toggle in red. |

## Chart and diagram colors

The site's charts are court diagrams. Official colours match the user's magnetic pregame board and are used for zones, lines, chips and table markers. Colour is never the only cue: every official also carries a letter (L, T, C, R, U).

| Series | Light | Dark | Used for |
|---|---|---|---|
| Lead | `#D98200` | `#F0A030` | Lead zone, Lead lines, L / U chips (navy letter) |
| Trail | `#2563EB` | `#6A9BF0` | Trail zone, Trail lines, T / R chips (white letter) |
| Center | `#1E9A6A` | `#3FC08F` | Center zone, C chip |
| Offense players | `#FFFFFF` fill, navy stroke | card fill | Numbered circles |
| Defense players | `#7A1F2B` | `#7A1F2B` | Numbered circles, white numbers |
| Ball | `#E8742B` | `#E8742B` | Ball marker |
| Court floor / paint / lines | `#EFD9B6` / `#E3C394` / `#6E4F24` | `#3A2C1C` / `#4A3824` / `#D2AC72` | Drawn courts |
| Focus area | Navy dashed 2.5px | Light dashed | "What this official watches" rings |

Zone fills are the series colour at 22–24% opacity. Diagram labels and player numbers use Atkinson Hyperlegible 700 at 13–24px.

For any future data chart (quiz scores, progress), use this categorical order: Court Navy `#0E1B33`, Whistle Red `#C8102E`, Championship Gold `#F2B705`, Trail Blue `#2563EB`, Center Green `#1E9A6A`, with direct labels and a data table fallback.

---

## Anti-patterns to avoid (referee training site)

1. **Kid or toy styling.** The generator's first match was Claymorphism with Baloo 2 + Comic Neue for "educational apps". Officials are adults studying a professional skill; no bubbly shapes, cartoon fonts or playful colours.
2. **Color as the only signal.** Lead, Trail and Center must always also show a letter or name. Never say "the orange official" without "Lead".
3. **Tiny or condensed numbers.** No step numbers, player numbers, times or counts in a condensed display face or below 13px. Use Atkinson Hyperlegible.
4. **All-caps body text.** Bebas Neue is for headings only. Rules and explanations stay in sentence case.
5. **Gray-on-gray and low-contrast captions.** Captions explain the diagram; keep them at 4.5:1 or better.
6. **Cropped or shrunk diagrams.** Court diagrams must show the whole court area and open full screen on tap. No `object-fit: cover` on diagrams.
7. **Decorative motion.** No scroll-triggered fades, parallax or animated backgrounds. A referee studying in a locker room needs the page still.
8. **Hover-only information.** Everything must be reachable by tap and keyboard (quiz answers, enlarged images, crew switch).
9. **Emoji as icons or arrows in buttons.** Use SVG icons and plain words.
10. **More than one primary button per view.** The red button is the single next step.
11. **Dense walls of text.** Break rules into steps, duty cards and short bullets; keep lines under 70 characters.
12. **Gradients or textures over diagrams.** The court must read clearly; decoration stays in the header stripe only.
13. **Horizontal scrolling on phones.** Only wide tables scroll, inside their own container.

## Adjustments from the generator

| Generator said | Used | Why |
|---|---|---|
| Background `#FEF2F2` (pink), foreground `#7F1D1D` (maroon) | `#F6F7F9` and Court Navy `#0E1B33` | A tutorial reads all day; a neutral ground and navy text are calmer, and navy echoes the hardwood-and-uniform world. |
| Primary `#DC2626` | Whistle Red `#C8102E` | Slightly deeper red passes 6.3:1 with white text. |
| Border `#FECACA` | `#D5DAE1` | Pink borders tinted every card. |
| Accent "championship gold" mentioned but dropped | Gold `#F2B705` kept for highlights, step numbers and the crew switch | Gives a second strong colour for "look here" without competing with the red CTA. |
| Card hover lift `translateY(-2px)` on all cards | Hover only on clickable crew cards, colour ring, no lift | Most cards here are not links. |
| "Hero-Centric, single CTA" page pattern | Navy hero band on every page, content blocks below | This is a reference site with many pages, not a landing page. |
| Anti-patterns "Static content, poor fan engagement" | Replaced with the list above | Those were written for fan sites, not training material. |
| No numeric font | Atkinson Hyperlegible for all numbers and small text | Required for readability of numbers, stats and small labels. |

## Pre-delivery checklist

- [ ] All pages use the tokens above; no raw hex in components except diagram literals.
- [ ] Numbers, stats and small text are in Atkinson Hyperlegible.
- [ ] Text contrast at least 4.5:1 in light and dark.
- [ ] Visible focus on every link, button and quiz question.
- [ ] Touch targets 44px or larger.
- [ ] `prefers-reduced-motion` respected.
- [ ] No horizontal scroll at 375px; layouts checked at 375, 768, 1024 and 1440px.
- [ ] Diagrams open full screen and close with Esc.
