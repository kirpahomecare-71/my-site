# Rebrand the Kirpa Home Care website to the official logo colours

## Goal
The site currently uses a **purple / green / black** palette that has nothing in common with the official logos. The logo files (`images/logo/*.svg`, `*.png`, `*.jpg`) use exactly two brand colours plus white:

| Swatch | Hex | Role in the logo |
|---|---|---|
| 🟢 Deep Teal | `#3A6865` | Circle ring, lettering, caring hand |
| 🟠 Coral | `#FA8E68` | House and medical cross |
| ⚪ White | `#FFFFFF` | Background, negative space |

This plan swaps the whole site over to a palette built from these colours. Every text/background pair is checked against **WCAG 2.1 AA** (4.5:1 for normal text, 3:1 for large text and UI graphics), so nothing blends together.

> [!NOTE]
> The site is plain static HTML with one stylesheet ([style.css](file:///c:/Users/preet/source/repos/kirpa-home-care-my-site/css/style.css)). Almost every colour comes from `:root` variables, so most of the change happens in one place. The rest is a small number of hard-coded values in CSS and HTML (listed below).

---

## User Review Required

> [!IMPORTANT]
> **Coral can't hold white text.** White on `#FA8E68` scores only **2.30:1**, and coral text on the brand teal scores only **2.73:1**. Both fail. The palette handles this with three rules:
> 1. **Coral fills use dark-teal text** (`#1F3D3B` on coral = **5.11:1** ✅). For example, the main "Call / Book" buttons become coral with dark-teal text.
> 2. **Large dark sections (hero, page headers, process, contact card) use a deeper teal `#1F3D3B`** rather than the exact logo teal. On it, white scores 11.74:1 and coral 5.11:1, so coral accents stay readable.
> 3. **Coral-coloured text on light backgrounds uses a darker "terracotta" shade `#A8431F`** (6.02:1 on white). Bright coral appears on light backgrounds only as fills, borders or decoration, never as small text.

---

## Open Questions

> [!IMPORTANT]
> **1. Primary call-to-action colour.** My recommendation is **coral buttons with dark-teal text**. They're warm, match the house in the logo and stand out on both the teal hero and white pages. The alternative is **teal buttons with white text**, with coral only as an accent. That option is calmer but less eye-catching. Which do you prefer?

> [!IMPORTANT]
> **2. Page background tone.** I suggest a very soft warm off-white (`#FBF8F5`). It pairs well with coral and is gentler on the eyes than pure white. Would you rather keep a neutral/cool off-white?

**3. Cleanup (optional, recommended):** rename the CSS variables (`--purple-*` → `--teal-*`, `--green-*` → `--coral-*`) and the class `.btn-outline-purple` → `.btn-outline`, updating every HTML page. The code would then match the brand, and future edits would be less confusing. Visitors won't see any difference. If you'd rather I touch the HTML as little as possible, I can keep the old names and change only their values.

---

## New palette (design tokens)

```mermaid
flowchart LR
  subgraph Teal["Teal family (from #3A6865)"]
    T950["teal-950 #162D2B<br/>top bar, footer"]
    T900["teal-900 #1F3D3B<br/>hero, page headers, dark sections"]
    T800["teal-800 #2C5350<br/>hover states"]
    T700["teal-700 #3A6865<br/>BRAND: links, icons, nav"]
    T100["teal-100 #E3EEEC<br/>icon tiles"]
    T50["teal-50 #F1F6F5<br/>light section bg"]
  end
  subgraph Coral["Coral family (from #FA8E68)"]
    C700["coral-700 #A8431F<br/>coral TEXT on light bg"]
    C500["coral-500 #FA8E68<br/>BRAND: buttons, accents on dark"]
    C300["coral-300 #FFB89E<br/>eyebrows on dark"]
    C100["coral-100 #FDE9E0<br/>icon tiles"]
    C50["coral-50 #FFF4EF<br/>warm section bg"]
  end
```

### Verified contrast ratios (all measured)

| Foreground | Background | Ratio | Used for | Result |
|---|---|---|---|---|
| White | teal-900 `#1F3D3B` | 11.74 | Hero / header text | ✅ AAA |
| Coral `#FA8E68` | teal-900 | 5.11 | Hero highlight words, step numbers | ✅ AA |
| Coral `#FA8E68` | teal-950 `#162D2B` | 6.32 | Footer link hover | ✅ AA |
| teal-900 | Coral `#FA8E68` | 5.11 | **Primary button text** | ✅ AA |
| White | teal-700 `#3A6865` | 6.27 | Teal buttons, sidebar CTA | ✅ AA |
| teal-700 | White | 6.27 | Links, nav active, icons | ✅ AA |
| coral-700 `#A8431F` | White | 6.02 | Eyebrow labels, "Learn more" | ✅ AA |
| coral-700 | coral-50 `#FFF4EF` | 5.57 | Text on warm sections | ✅ AA |
| ink-900 `#1E2B2A` | off-white `#FBF8F5` | 13.74 | Headings | ✅ AAA |
| ink-700 `#33403F` | off-white | 10.12 | Body text | ✅ AAA |
| ink-500 `#5A6867` | off-white / teal-50 | 5.46 / 5.39 | Secondary text | ✅ AA |
| ❌ White | Coral | 2.30 | *Never used* | — |
| ❌ Coral | teal-700 | 2.73 | *Never used* | — |

---

## Proposed Changes

### 1. Design tokens — `css/style.css`

#### [MODIFY] [style.css](file:///c:/Users/preet/source/repos/kirpa-home-care-my-site/css/style.css#L1-L37) — header comment and `:root`

```diff
-   Brand: Purple / Green / Black / White
+   Brand: Deep Teal #3A6865 / Coral #FA8E68 / White (from official logo)
 :root{
-  --purple-900:#3B1B5C; --purple-700:#5B2A86; --purple-600:#6E3AA0;
-  --purple-100:#F1E9F8; --purple-50:#F8F4FC;
-  --green-700:#2E8B4E; --green-600:#3DAA5C; --green-500:#4FBE6E; --green-100:#E6F6EA;
-  --ink-900:#1A1620; --ink-700:#332C3D; --ink-500:#6E6678; --ink-300:#A39CAE;
-  --off-white:#FAF9FC; --line:#E7E1ED;
-  --shadow-soft:0 10px 30px -12px rgba(59,27,92,0.18);
-  --shadow-card:0 6px 20px -8px rgba(59,27,92,0.14);
+  /* Teal (logo ring & lettering) */
+  --teal-950:#162D2B; --teal-900:#1F3D3B; --teal-800:#2C5350;
+  --teal-700:#3A6865; --teal-100:#E3EEEC; --teal-50:#F1F6F5;
+  /* Coral (logo house & cross) */
+  --coral-700:#A8431F; --coral-500:#FA8E68; --coral-400:#FB9F7E;
+  --coral-300:#FFB89E; --coral-100:#FDE9E0; --coral-50:#FFF4EF;
+  /* Neutrals, tinted toward teal so they harmonise */
+  --ink-900:#1E2B2A; --ink-700:#33403F; --ink-500:#5A6867;
+  --off-white:#FBF8F5; --line:#E4E9E7;
+  --shadow-soft:0 10px 30px -12px rgba(31,61,59,0.20);
+  --shadow-card:0 6px 20px -8px rgba(31,61,59,0.16);
```

### 2. Component-by-component colour mapping (same file)

| Component | Current | New | Design tweak |
|---|---|---|---|
| Focus ring | green-500 | `teal-700` (light bg); `coral-500` inside dark sections | Clearly visible on every background |
| `.eyebrow` | green-700 text / green-600 bar | `coral-700` text, `coral-500` bar | — |
| `.btn-primary` | green-600 / white | **`coral-500` bg, `teal-900` text**, coral glow shadow | Hover gets *lighter* (`coral-400`) plus a lift, so contrast improves on hover |
| `.btn-outline` (was `-purple`) | purple outline | `teal-700` outline/text → hover fills teal-700 with white text | — |
| `.btn-dark` | ink-900 → purple hover | `teal-900` → hover `teal-800` | — |
| `.btn-secondary` (on dark) | white 55% border | unchanged (white on teal) | Border raised to 70% for clarity |
| Top bar | ink-900 | `teal-950`; link hover `coral-300` | — |
| Header | white | white + **3px coral top accent line** | Nav link hover/active = `teal-700` plus a 2px coral underline indicator |
| Brand name span | green-600 | `coral-700` | — |
| Dropdown / sidebar hover | purple-50 / purple-700 | `teal-50` / `teal-800` | — |
| Nav phone | purple | `teal-700` text, `coral-100` icon tile with `coral-700` icon | — |
| Mobile drawer overlay | rgba(26,22,32,.55) | rgba(22,45,43,.6) | — |
| **Hero** | purple-900 + purple→green swoosh | `teal-900` + teal→coral low-opacity swoosh | Highlight word in coral; eyebrow `coral-300`; lead text 85% white |
| Hero tag (top card) | green-600 / white | `coral-500` / `teal-900` text | — |
| Hero badge | green-100 / green-700 icon | `teal-100` / `teal-700` icon | — |
| Trust strip icons | purple-50 / purple-700 | `coral-100` / `coral-700` | Warm accent row under the teal hero |
| Service cards | purple/green alternating tiles | **teal / coral alternating tiles** (`teal-100`+`teal-700`, `coral-100`+`coral-700`) | On hover a 3px coral top border appears; "Learn more" in `teal-700` |
| Split float card | ink-900, green number | `teal-900`, coral number | — |
| Check-list ticks | green-100 / green-700 | `teal-100` / `teal-700` | — |
| Process section | purple-900, green numbers | `teal-900`, coral step numbers | Step cards get a coral number badge |
| Area list pins | green-600 | `coral-700` | — |
| Testimonials | purple-50 bg, green stars | **`coral-50` warm bg**, stars in a deeper coral that meets 3:1 on white (exact shade finalised and measured during implementation) | Avatars `teal-100` / `teal-800` |
| CTA banner | purple gradient | `teal-700` → `teal-900` gradient | Large soft coral circle decoration in one corner |
| FAQ plus icon | purple-50 → green open | `teal-50`/`teal-700` → open: `coral-500` bg, `teal-900` icon | — |
| Page header (sub-pages) | purple-900 | `teal-900`; breadcrumb hover `coral-300` | — |
| Prose bullets | green-600 | `coral-500` dots (decorative) | — |
| Sidebar CTA | green-700 | `teal-700` / white | — |
| Contact info card | purple-900, green icons | `teal-900`, `coral-300` icons | — |
| Footer | ink-900 | `teal-950`; link hover `coral-500` (6.32:1) | Thin coral line above the footer bottom bar |
| Mobile call bar | green-600 / white | `coral-500` / `teal-900` text | — |
| `.bg-light` / `.bg-dark` | purple-50 / ink-900 | `teal-50` / `teal-900` | — |

Hard-coded `rgba(61,170,92,…)` (green glow) becomes a coral `rgba(250,142,104,…)` glow. The neutral `rgba(255,255,255,…)` overlays stay as they are, since they work on teal.

---

### 3. HTML pages (14 files)

#### [MODIFY] `index.html`
- Hero SVG gradient `#heroGrad`: `#6E3AA0` → `#3A6865`, `#3DAA5C` → `#FA8E68` (opacity reduced to ~0.18 so the hero text stays crisp); decorative circle `#3DAA5C` → `#FA8E68`.
- Line 493: inline `color:#4FBE6E` on the eyebrow → remove it, and use a CSS rule for dark-section eyebrows (`coral-300`).

#### [MODIFY] `about.html`, `careers.html`, `contact.html`, `faq.html`, `services.html`, `service-areas.html`, `service-*.html` (×5)
- Decorative page-header circle `fill="#3DAA5C"` → `fill="#FA8E68"`.
- The 5 service pages: delete the inline `.cta-banner` purple gradient (`style="background:linear-gradient(…purple…)"`) so the CSS rule controls it.
- `.btn-outline-purple` → `.btn-outline` (if question 3 is approved).

#### [MODIFY] `privacy-policy.html`
- `style="color:var(--purple-700)…"` → `var(--teal-700)`.

#### [MODIFY] All 14 pages — `<head>`
- Add `<meta name="theme-color" content="#1F3D3B">` so mobile browser chrome is brand-coloured.

> [!NOTE]
> **Logos stay as they are.** `logo_white.png` (teal lettering on a white disc) is in the white header, and `logo.png` (white lettering, for dark backgrounds) is in the dark footer. Despite the file names, both are correct for their backgrounds. The new teal footer will show the logo with its white lettering just as well as the current black one does.

#### No changes
- `js/main.js` sets no colours.

---

## Verification Plan

### Automated
1. **Leftover-colour check:** search for any remaining old colour or variable: `purple`, `green-`, `#3DAA5C`, `#4FBE6E`, `#6E3AA0`, `#5B2A86`, `#3B1B5C`, `rgba(61,170,92` and `rgba(59,27,92`. The expected result is zero matches.
2. **Contrast script:** a Node script in the scratch folder that runs the WCAG formula on every foreground/background pair in the mapping table. Every text pair must be ≥ 4.5:1 (or ≥ 3:1 for large text and icons).
3. **Undefined-variable check:** every `var(--…)` used in the CSS and HTML must be defined in `:root`.

### Visual
4. Serve the site locally and capture desktop and mobile (≈390px) screenshots of `index.html`, a service page, `contact.html` and `faq.html`. The screenshots will show the hero, buttons (normal and hover), cards, FAQ open state, footer, mobile drawer and mobile call bar. I'll include them in a walkthrough.

### Manual (for you)
- Open the site and check that the hero, buttons and footer feel on-brand next to the logo.
- On your phone, check the sticky "Call" bar and the browser's top-bar colour.
