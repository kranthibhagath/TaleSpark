# TaleSpark design system: The Lit Window

Status: direction approved 30 December 2026. Not yet applied to the code.

TaleSpark is a place to read. Launch covers English novels and short stories.
Poetry, jokes, Telugu and Hindi come later, so nothing here should block them.

## The idea

An illustrated hillside town at dusk, where every lit window is a story. Choose a
window and the story inside is revealed.

The light has one meaning everywhere: **a story is here, or you are here.**

## Principles

1. **The story comes first.** Lead with titles, opening lines and reading time.
2. **Expressive outside, quiet inside.** The homepage can be a scene. The reading page is only text.
3. **Light means something.** Never use Spark as decoration.
4. **Every script is a first-class script.** Layouts must survive Telugu and Hindi.

## Color

Contrast ratios are measured. Text needs at least 4.5:1; control borders and
meaningful graphics need at least 3:1.

### Core

| Token | Value | Use | Contrast |
|---|---|---|---|
| `ink` | `#16213D` | Text, night scenes | 14.9:1 on Paper |
| `paper` | `#F6F8F8` | Page background | |
| `white` | `#FFFFFF` | Cards, inputs, dialogs | |
| `mist` | `#E3E9EC` | Quiet fills, decorative dividers | Ink on it: 13:1 |
| `slate` | `#55617A` | Secondary text | 5.8:1 on Paper, 5.1:1 on Mist |
| `control` | `#76839A` | Input and control borders | 3.6:1 on Paper |
| `indigo` | `#2F4BA8` | Links, primary buttons, focus | 7.3:1 on Paper |
| `indigo-deep` | `#263D8A` | Primary button hover | White on it: 9.9:1 |
| `spark` | `#F5B52E` | Lit windows, progress on dark | 8.7:1 on Ink |
| `moonlight` | `#B9C4D6` | Secondary text on Ink | 9:1 on Ink |

**Spark is only 1.7:1 on Paper.** On light backgrounds, never use it for text,
icons or progress. As a fill, it needs Ink text on top.

### Messages

| Token | Value | Contrast on Paper |
|---|---|---|
| `danger` (Madder) | `#A8324A` | 6.1:1 |
| `success` | `#1F6B4F` | 6:1 |
| `warning` | `#7A4F00` | 6.7:1 |
| `info` | `#2F4BA8` | 7.3:1 |

Always pair a message color with an icon or words.

### Reading themes

| Role | Day | Dusk | Night |
|---|---|---|---|
| Background | `#FCFCFA` | `#E9DDD0` | `#12182A` |
| Story text | `#1C2333` (15.3:1) | `#33261F` (10.9:1) | `#C9CEDA` (11.2:1) |
| Secondary text | `#55617A` (6.1:1) | `#66533F` (5.5:1) | `#98A2B8` (6.9:1) |
| Links, focus | `#2F4BA8` (7.6:1) | `#2F4BA8` (5.8:1) | `#9DB2F2` (8.5:1) |
| Control borders | `#76839A` | `#7D6A57` (3.9:1) | `#6B7690` (3.9:1) |
| Progress line | `#2F4BA8` | `#2F4BA8` | `#F5B52E` (9.7:1) |

These themes apply only to the reading page. The rest of the site launches in light
mode, with Ink used for scenes. On first visit the reader follows the device setting
(light: Day, dark: Night); after that, the reader's own choice wins. Night panels use
`#1C243B`.

## Typography

| Role | English | Telugu (later) | Hindi (later) |
|---|---|---|---|
| Headings, interface | Anek Latin | Anek Telugu | Anek Devanagari |
| Story text | Literata | Tiro Telugu | Tiro Devanagari Hindi |

All are on Google Fonts. At launch, load only Anek Latin and Literata.

| Style | Mobile | Desktop | Line height | Font and weight |
|---|---|---|---|---|
| Display | 40px | 72px | 1.05 | Anek 700 |
| Page title | 32px | 44px | 1.15 | Anek 700 |
| Section title | 24px | 28px | 1.25 | Anek 600 |
| Card title | 18px | 20px | 1.3 | Anek 600 |
| Opening line | 18px | 20px | 1.5 | Literata 400 italic |
| Body | 16px | 16px | 1.55 | Anek 400 |
| Small | 14px | 14px | 1.45 | Anek 500 |
| Story text | 18px | 20px | 1.7 | Literata 400 |

Use `rem` in code so text follows the reader's browser setting. Nothing goes below 14px.

### Rules that protect Telugu and Hindi

- Set the correct `lang` on the page, and on any title or passage in another language.
- No letter-spacing and no all-caps. Letter-spacing breaks joined letters.
- Don't fix the height of anything that holds text. Buttons use a minimum height.
- Start from a line height of 1.4 for headings and 1.9 for story text, then test with real readers.
- Tiro has one weight, so show emphasis inside stories with italics, never faux bold.

## Spacing and layout

- **Scale:** 4, 8, 12, 16, 24, 32, 48, 64, 96px.
- **Page margins:** 16px mobile, 24px tablet, 32px desktop.
- **Widths:** 1200px for pages, about 65 characters for story text.
- **Breakpoints:** Tailwind's defaults (`sm` 640, `md` 768, `lg` 1024, `xl` 1280).
- Leave more space between sections than within them.

## Shape and depth

- **Corners:** 4px on covers, 8px on buttons and inputs, 12px on cards and dialogs.
- **Cards:** flat White on Paper. Use a Mist border only where the edge gets lost.
- **Shadows:** only on things that float, such as menus, dialogs and bottom sheets:
  `0 8px 24px rgb(22 33 61 / 0.16)`.
- No glass or blurred panels.

## Illustration

- Layered cut-paper shapes: flat color, clear silhouettes, light from the windows.
- An original hillside town with verandas, tiled roofs, terraces and stairways.
- Draw places and light. Avoid festival, temple and costume clichés.
- Start with a simple layered SVG. Keep text out of the artwork so it can be translated.
- **Stories without a cover:** a single window on a color field, with the real title set in Anek.

## Components

Build on the shadcn/ui components in `src/components/ui`.

Every interactive component needs default, hover, focus, pressed and disabled states,
plus loading and error states where they apply.

| Component | Design |
|---|---|
| Primary button | Indigo with White text; Indigo Deep on hover. One per view. On Night: `#9DB2F2` with `#12182A` text |
| Button on a scene | Spark with Ink text |
| Secondary button | White with a Control border and Ink text |
| Quiet button | Indigo text, Mist on hover |
| Danger button | Madder with White text, always with a clear verb |
| Input | White, Control border, visible label above, error text below |
| Novel card | Upright 2:3 cover, title, author, chapter count |
| Short story row | Opening line first, then title, author, reading time |
| Filter chip | Control border; Ink fill and a check mark when selected |
| Progress | Thin line plus words, such as "Chapter 4 of 18" |
| Dialog | Centered on desktop, bottom sheet on mobile |
| Toast | Ink with White text. Never the only place an error appears |
| Loading | Mist placeholders in the shape of the content |
| Empty state | One dark window, one sentence, one useful action |

**Focus:** a 2px outline with a 2px gap. Indigo on light backgrounds, Spark on Ink,
`#9DB2F2` on the Night theme.

**Touch targets:** at least 44 by 44px.

**Navigation:** Home, Browse, Search and Library. Across the top on desktop, along the
bottom with icon and label on mobile. Hidden on the reading page.

## Screens

### Homepage

1. The town fills most of the first screen, leaving a glimpse of the content below. It holds a short headline and one "Start reading" button.
2. Three to five lit windows are featured stories. Hover, focus or tap shows the title, opening line and reading time.
3. Below: Continue reading (only if there is something to continue), short stories by reading time, then novels.

**Mobile:** a cropped scene with a swipeable row of the same stories beneath it. Tiny
windows are never the only way in.

### Browse

- Search first, then tabs for All, Novels and Short stories.
- Filter by genre, length and mood: beside the results on desktop, in a bottom sheet on mobile.
- Show the result count and active filters. Keep filters in the URL so Back works.
- Novels use a cover grid; short stories use rows.
- No results: say what was searched and offer to clear the filters.

### Story detail

- Cover, title, author, description, reading time, genre and content notes.
- "Start reading" becomes "Continue" once begun. It stays reachable on mobile.
- The first paragraph can be read straight away.
- Novels list their chapters. Short stories don't.

### Reading page

- Story text only: no artwork, suggestions or decorative motion.
- Controls hide while reading. They return on a tap, an upward scroll or keyboard focus, and never shift the text.
- Settings: text size (16 to 28px), line spacing (1.5, 1.7, 2.0) and theme. Changes show immediately and are remembered.
- Save the reader's place automatically.
- End of a chapter: the next chapter. End of a story: a quiet finish, then one or two suggestions.

## Motion

| Use | Duration |
|---|---|
| Hover, press, focus | 150ms |
| Menus, sheets, reader controls | 200 to 250ms |
| Homepage windows lighting up | Once per visit, under 1.5s in total |

- Ease out with `cubic-bezier(0.2, 0, 0, 1)`. No bounce.
- Animate only opacity and transform.
- Nothing loops, plays by itself or delays reading. The button works before the windows finish lighting.
- **With `prefers-reduced-motion`:** the town appears already lit. No parallax, sliding or automatic movement.

## Accessibility

Target: WCAG 2.2 AA.

- Everything works by keyboard, in a sensible order, with a "Skip to content" link.
- Each window is a real link named with its story title. The scenery is hidden from screen readers.
- Pages work at 200% zoom and at 320px wide without sideways scrolling.
- Never rely on color or light alone. A lit window also has a label.
- Use real headings and paragraphs in stories so screen readers and reading modes work.

## Writing

- Plain, warm and short. Buttons say what happens: "Start reading", "Clear filters".
- Errors say what went wrong and what to do next.
- Never invent ratings, reader counts or quotes.

## Do and don't

| Do | Don't |
|---|---|
| Let one scene carry the homepage | Put artwork behind every section |
| Use Spark for stories and place | Use Spark for decoration or text on Paper |
| Lead short stories with their opening line | Make every story the same card |
| Use Anek at confident sizes | Use thin, elegant serif headlines |
| Write headings that stand alone | Add small spaced-out labels above headings |
| Show real information | Add rows of statistics |

## Still to decide

- **Accounts:** without them, Library and reading progress are saved only on that device.
- **Story sources:** original, licensed or public domain. Affects covers and author details.
- **Logo:** none supplied yet.
- **Outside this design until confirmed:** AI story generation, subscriptions and author publishing.
