# PackAge+ 配客嘉 — Design System

> No.1 環保科技社會企業 · 循環服務領導品牌
> Taiwan's first and leading circular packaging service

## 1. Brand at a glance

**PackAge+ 配客嘉** is a Taiwan-based environmental-tech social enterprise founded in 2019. They operate the country's most complete **circular packaging system** — reusable boxes, totes and inner protection that travel from supplier → brand → consumer → return point → cleaning partner → back into circulation.

The brand sits at the intersection of three audiences:

- **B2B supply chain** — semiconductor, electronics, medical, FMCG manufacturers buying into circular logistics
- **B2C retail / e-commerce** — shoppers receiving goods in returnable packaging from MOMO, brand partners, food delivery, retail chains
- **Social impact partners** — 45+ social welfare organizations whose members handle the cleaning of returned packaging, earning stable income

Public-facing English name on the wordmark is **PackAge+** (note the capital `A` — the wordmark visually emphasizes it). The Traditional Chinese name **配客嘉** is paired with the wordmark in most marks.

### Sub-brands / product lines
| Line | Chinese | What it is |
|------|---------|-----------|
| **P+ 循環包裝 / 循環服務** | Circular packaging service | The flagship — reusable PP boxes, paper boxes, cushioning, tote bags + return network |
| **Re+ 永續嚴選** | Sustainable Re+ Select | A curated DTC line of eco-friendly products sold on their own e-commerce shop |
| **Re+ Member** | Sustainability community | Editorial + community platform for sustainability advocates |
| **ESG 供應鏈方案** | ESG supply chain solution | The B2B sales offering profiled in the sales kit |

## 2. Source materials

This system was built from these sources (the reader will likely **not** have direct access — listed so they can be re-attached if needed):

- `uploads/sales-kit.pdf` — 43-slide ESG supply-chain Sales Kit, version `0507_griffin移除logo版本` (May 2026). Text extracted to `research/pdf-text.md`.
- A "Logo & Logo Guideline" zip (`配客嘉 - Logo & Logo Guideline-20260519T030408Z-3-001.zip`) **was referenced in the brief but not actually uploaded** to the project. We worked around this by pulling the wordmark + horizontal logo directly from `package-plus.com`. **🟡 Action for user: please re-attach the logo guideline zip so we can replace placeholder marks with the official versions, including any submarks, vertical lockups, and clear-space rules.**
- Public website: <https://package-plus.com/> — used for additional brand context, hero imagery, and copy voice.
- Contact (from sales kit): Marco Wang · `marco.wang@packageplus-tw.com`

## 3. Index of this system

```
README.md              ← you are here
SKILL.md               ← agent-skills entrypoint (`packageplus-design`)
colors_and_type.css    ← CSS custom properties — color, type, spacing tokens
fonts/                 ← (uses Google Fonts CDN — see colors_and_type.css)
assets/                ← logos + brand photography + decorative SVG motifs
research/              ← pdf-text.md (extracted sales-kit copy)
preview/               ← Design System tab cards (Type, Colors, Spacing, Components, Brand)
slides/                ← 16:9 sample slides matching the sales-kit template
ui_kits/
  marketing-site/      ← package-plus.com replication (header, hero, sections, footer)
  esg-portal/          ← B2B carbon-tracking dashboard (replicates "carbon mgmt platform")
```

## 4. Content fundamentals

PackAge+'s copy is **bilingual Traditional Chinese / English**, with Chinese as the primary language and English used for product names, taglines, and the wordmark itself.

### Tone
- **Mission-led, not preachy.** Sentences open with "致力" (committed to), "讓" (let / enable), "打造" (build). The brand frames sustainability as a *practical* business advantage rather than a moral stance.
- **Inclusive "we / 我們"** — copy almost always speaks as a collective ("我們希望", "我們提供的服務", "we want to..."). Customers are addressed as **您** (the polite "you").
- **Concrete, number-backed.** Almost every claim is paired with a stat: "100萬件 / 循環包裝使用", "-27.9萬 KG / 一次性包裝垃圾", "減碳 50.6%", "4,700 個歸還據點", "45 家社福機構". Vague green-washing language is avoided.
- **Quietly confident.** Self-positions as "NO.1 環保科技社會企業" and "循環服務領導品牌" without exclamation marks.
- **Pain → Solution framing** (especially in B2B materials). Most product slides are split into two columns: "如果沒有我們 (Without us)" — the customer's current pain — and "我們提供的服務 (What we provide)" — the fix.

### Casing
- English brand name is always `PackAge+` with capital `A` (it's an intentional pun: "Pack" + "Age" with "+" suggesting a leafed plus / growth). When the wordmark isn't being typeset directly, `Package+` and `PackAge plus` also appear in legal contexts (e.g. *PackAge plus Co., Ltd.*).
- Product line prefixes: `P+` (circular service) and `Re+` (consumer products / membership). Always with capital R and capital P.
- Chinese headings use no quotation marks. Tagline phrases sometimes use 「角括號」 (corner brackets) for emphasis — e.g. 「循環包裝」 not "循環包裝".

### "I" vs "you"
- We / 我們 (PackAge+) — used freely
- You / 您 (customer) — polite formal form, always; never the casual 你
- Third-party numbers ("企業", "消費者") are referenced as proof points

### Punctuation & layout quirks
- The footer of every internal slide reads: `PackAge+ Confidentia[l], Please Do Not Distribute.｜機密文件 請勿外傳。` — note the **full-width pipe** `｜` as separator.
- Slide titles often use a Chinese verb-phrase headline + an English subhead beneath. E.g. *"從內襯到提袋，每一層包裝都能進入循環"*.
- Bullet copy avoids periods at the end of items.

### Emoji
- **No emoji** in B2B sales material or on the website. The "+" in the wordmark is treated as a decorative leaf-shape glyph, not as a "plus" emoji. Don't use 🌱 / ♻️ in mockups — instead, use the leaf-plus icon or sustainability icons in the brand's geometric style.

### Sample copy snippets
- Mission: 「致力減少一次性垃圾，讓包材不再只是耗材！」
- Sub-headline: 「打造台灣最完善的包裝循環系統」
- Service promise: 「不改變現有作業流程，直接替換一次性紙箱即可啟動循環」
- Customer-pain framing: 「如果沒有我們 / 我們提供的服務」 (two-column comparison)
- ESG framing: 「ESG 已從趨勢 → 主流資產配置」

## 5. Visual foundations

### Color
The brand color is a **single vivid mint-green**: `#0FF497` (the wordmark literal) which appears slightly desaturated in some lockups as `#00CC89`. Everything else is built around it:

- **Primary** — `#0FF497` mint green (the "PackAge+ green"). Used for the wordmark, CTAs, accent shapes, hover states, and the iconic **leaf-plus glyph** in the logo.
- **Deep ink** — `#2F3234` — the dark gray of the Chinese characters in the wordmark. NOT pure black (`#000`); always a slightly warm graphite.
- **Neutrals** — paper white `#FFFFFF`, page wash `#F6F8F5` (an extremely subtle green-tinted off-white), light divider `#E8ECE6`, secondary text `#6B7271`.
- **Photography accents** — hero imagery brings in **warm cream / tan** (`#ECDAB5`) and softer **natural mid-greens** (`#82CC9A`) from real packaging photography.
- **Functional** — danger `#E5484D`, warning `#F5A524`, info `#2B7CFF`. Use sparingly; primary green carries most "good / yes / impact" signaling.

See `colors_and_type.css` for the full tokenized scale.

### Type
- **Display / brand** — the wordmark is a custom geometric rounded sans. We substitute Google Fonts **Sora** for English headlines (closest match for the geometric circles and rounded terminals). 🟡 **Substitution flagged** — original brand font is custom and not redistributed in any guideline we have; please share if the official font becomes available.
- **Headings (Chinese)** — `Noto Sans TC` (700 / 900) — Taiwan-standard webfont, near-universal pairing for traditional Chinese editorial.
- **Body (Chinese + English)** — `Noto Sans TC` 400/500 paired with `Inter` 400/500 for inline English.
- **Mono** — `IBM Plex Mono` (for data, tables, code).

Type sizing follows a 1.2 modular scale anchored at 16px body. Headings are **bold (700+)** and **tight (line-height 1.15)**; body is comfortable (1.6). Chinese benefits from extra letter-spacing-equivalent: `letter-spacing: 0.02em` on Chinese headings.

### Spacing
4px base, multiplied: **4 / 8 / 12 / 16 / 24 / 32 / 48 / 64 / 96 / 128**. Section vertical padding on marketing pages is generous — 96–128px between sections. B2B reports are denser (48–64px section padding).

### Backgrounds
- **Mostly white or paper-cream** — content sits on white, sections alternate with `--surface-wash` (the green-tinted off-white).
- **Full-bleed photography** is reserved for hero blocks and section openers. Style is **warm natural light, shallow depth of field, real product on neutral backgrounds**, with cream / soft-green color palettes. No flat illustration backgrounds.
- **Mint-green color blocks** appear as full-bleed section dividers (especially in the sales kit's "section title" slides like *配客嘉的使命與價值* / *ESG 市場趨勢分析*).
- No gradients in the brand language (occasional very subtle wash on photographic overlays). **Avoid blue-purple gradients** — they aren't brand.
- No repeating patterns or texture overlays.

### Animation
- **Calm, not bouncy.** Eases are `cubic-bezier(0.4, 0, 0.2, 1)` style — material-standard ease-in-out. Durations 200–400ms.
- Fades + slight upward translate (8–12px) on scroll-in.
- No spring physics. No bounces. No parallax (other than slow scroll-driven imagery).
- Button hover: 150ms ease; press: 100ms.

### Interaction states
- **Hover (primary button)** — background darkens ~8% (`#0FF497` → `#00DD80`). Subtle `transform: translateY(-1px)`.
- **Hover (text link)** — switches to brand green from ink color; underline appears.
- **Press** — `transform: scale(0.98)` + 50ms; no color change beyond hover.
- **Focus** — 2px outer ring in brand green with 2px offset (`outline: 2px solid var(--brand); outline-offset: 2px`).
- **Disabled** — 40% opacity, no hover.

### Borders & shadows
- Hairlines: `1px solid var(--border)` (`#E8ECE6`). Used on cards, dividers, table rows.
- **Card style**: white background, 1px border, **soft single-layer shadow** `0 2px 8px rgba(15, 32, 24, 0.06)`. Elevated/hovered cards lift to `0 8px 24px rgba(15, 32, 24, 0.08)`.
- **No inner shadows.** No heavy drop shadows. The brand feels material and physical (because the product literally IS physical packaging) — shadows are subtle, like real objects on a clean surface.

### Corner radii
- `4px` — chips, tags
- `8px` — buttons, form inputs
- `12px` — cards, panels
- `16–24px` — large hero containers, modal sheets
- Full pill — circular CTAs ("READ MORE", arrow buttons)

### Layout rules
- **12-column grid**, max content width **1200px** on marketing; **1280–1440px** on B2B tools.
- Side margins clamp `clamp(16px, 5vw, 96px)`.
- Section vertical rhythm: `96px` desktop, `64px` tablet, `48px` mobile.
- Sticky top nav with bottom hairline; nav height 72px desktop.

### Transparency & blur
- Used rarely — only on top-nav glass effect (`backdrop-filter: blur(12px)` over `rgba(255,255,255,0.85)`) and on photographic overlays (a soft 12% green tint for hero copy legibility).
- Modal scrims: `rgba(15, 32, 24, 0.48)`, no blur.

### Imagery mood
- **Warm and natural.** Real product photography, real people (logistics workers, social welfare workers, families). Cream / soft-green color cast. Daylight. Some grain in older shots; newer hero shots are clean and shallow-DoF.
- Avoid stock-blue, neon, cyberpunk, AI-generated illustrations.
- For abstract / conceptual visuals: hands forming circles, packaging stacks, leaves, return-flow diagrams.

## 6. Iconography

PackAge+ has **no proprietary icon system or icon font** that we can find in public materials. Internally, the sales kit uses simple geometric **outline icons** with rounded terminals — they match the wordmark's geometric DNA.

For this design system we use **Lucide** (`https://unpkg.com/lucide@latest`) as the icon library because:
- Outline style with rounded line caps matches the wordmark's terminals
- Free / open source / CDN-available
- Comprehensive coverage of logistics, package, recycle, leaf, dashboard, chart icons we need

🟡 **Substitution flagged** — Lucide is a closest-match stand-in for the brand's geometric outline icons. The user should sub in the real icon set if PackAge+ has one.

### Usage rules
- Stroke width: **1.75px** (slightly heavier than Lucide default for better Traditional Chinese visual weight)
- Icon color: inherits text color
- Size scale: `16 / 20 / 24 / 32 / 48`px
- Always paired with a label in B2B contexts (no icon-only navigation); standalone OK in toolbars

### Bespoke marks
- **The leaf-plus** is the brand's signature glyph — it's the `+` in PackAge+ (two leaf halves meeting at center). Used standalone as a bullet/marker, a list bullet, a section divider, and a logo lockup element. Stored as `assets/leaf-plus.svg`.
- **The "P+" / "Re+" monograms** appear in product-line callouts.

### Emoji & Unicode
- **No emoji used** in any brand material.
- Unicode geometric chars (· • → ✓) are used sparingly in lists and CTA arrows.

### Logo & asset inventory (in `assets/`)
- `logo-horizontal.webp` — small horizontal logo with `配客嘉` lockup (290×43)
- `logo-horizontal-rgb.png` — large hi-res wordmark only, RGB master (2487×574)
- `leaf-plus.svg` — the iconic leaf-plus glyph extracted from the wordmark
- `hero-circular-packaging.webp` — packaging on green backdrop (key hero)
- `hero-hands-circle.webp` — diverse hands stacking in a circle
- `product-box.webp`, `product-tissue.webp`, `product-detergent.webp` — Re+ product shots
- `banner-desktop.jpg` — vision / mission banner

## 7. Next steps & caveats

See top of this README and the **caveats** section in the chat summary. The main missing pieces are:
1. The **Logo & Guideline zip** never arrived in `uploads/` — we're using web-sourced logos.
2. The **brand display font** is custom; we substituted Sora.
3. No **proprietary icon system** found; we substituted Lucide.

## Provenance

Formalized by Open Design from candidate fa4afbe3-d318-4d51-99b6-30dcb8526cd6.
