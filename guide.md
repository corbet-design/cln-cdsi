# How to describe image styles

## 1. What this category decides, and its border

`cdsi` describes how still pictures look: essence, medium, rendering, surface texture, linework, stylisation, light, colour treatment, framing and optics.

What stays outside:
- **Exact graphics** (`cdsg`): charts, diagrams, icons and cards drawn by code or strict vector geometry.
- **Virtual actor faces** (`cdsf`): recurring characters' features, hair, gaze and clothing.
- **Shared visual tokens** (`cdsl`): colour roles, typography, spacing, corners and elevation. An image style may link to a look via `look`.
- **Brand marks** (`cdsb`): logos, avatars and core brand colours.
- **Motion** (`cdsm`): cuts, camera movement and pacing across time.
- **Making and delivery** (generators): engine or model names, seeds, samplers, file formats and platform pixel dimensions.
- **One-off requests** (the order): what a single picture shows this once.

## 2. Where to start: `essence` and the next five

Start with the `essence` group (`character`, `signature`, `never`) — it alone makes a usable entry. Viewers recognise a picture's style in a single glance from its global surface and openness (Oliva & Torralba) and from the maker's habitual edges and shadow transitions when two works share the same subject and measures (Morelli, Wölfflin). Put those unmistakable hallmarks in `signature`, not generic praise.

Next, fill in these five fields from `medium`, `light` and `colour`:
1. `medium` — `photograph`, `illustration`, `painting`, `3d-render`, ...
2. `shading` — how volume is rendered (`photoreal`, `cel-shaded`, `flat-fill`, `hatched`, ...).
3. `texture` — surface grain and finish (`clean`, `film-grain`, `paper-tooth`, `brushstrokes`, ...).
4. `light-quality` — shadow edge behaviour (`soft`, `hard`, `flat`, `mixed`).
5. `colour-harmony` — hue discipline (`natural`, `monochromatic`, `duotone`, `limited-palette`, ...), or `saturation = "none"` for black-and-white.

## 3. How to describe one well

**Use fields** for decisions a check or generator reads directly (`light-key`, `saturation`, `contrast`, `aspect`, `text-in-image`, `palette`).

**Use `words.md`** for what fields cannot hold: recurring subject motifs, how objects sit together, what makes a room feel lived-in rather than staged, or how colour restraint works in practice.

**What makers agree on when describing a picture:**
- **Describe positively what fills the space:** image models latch onto negated nouns (`"no crowds"`, `"without logos"`). Keep exclusions in `never`, and write positive visible facts in `words.md` (`"empty walkway"`, `"clean unmarked paper"`).
- **Name visible craft, never empty praise:** name materials, light direction, lens feel and surface grain instead of buzzwords (`"masterpiece"`, `"8k"`, `"hyperrealistic"`, `"professional"`).
- **Lead with medium and global look:** put image type and signature early, describe only what you want controlled, quote exact lettering when `text-in-image` allows it, and omit backdrop colour words when `background = "transparent"`.

**Use `examples/`** for what neither fields nor words can transmit cleanly: exact film grain structure, brushstroke rhythm, paper tooth, shadow falloff or the precise shade of a grade. An example listing `shows = [...]` overrides those fields at its own level and above.

**Choosing a good example and writing its `note`:** pick one picture that nails a single aspect (or a clear failure with `like = false`), keep `shows` narrow to what the picture actually demonstrates, and write `note` so a generator knows **what to copy (or avoid) and what to ignore** — e.g., `"Copy the soft side window light and subtle grain; ignore the subject and vertical crop."`

## 4. Sublevels and shared entries

- **Sublevels** (`entries/<name>/<sublevel>/`) adjust one style for a recurring context without changing its identity (`identity = true` fields: `character`, `signature`, `never`, `medium`, `shading`, `linework`, `stylisation`, `texture`, `light-quality`, `look`, `colour-harmony`, `palette`, `projection`). Typical sublevel changes: `light-key`, `light-source`, `shot-size`, `camera-angle`, `aspect`, `focus`, `negative-space`, `colour-temperature` or `text-in-image` (for example, `at-night` or `hero-wide`). List inherited fields that no longer apply in `clear = [...]`.
- **Shared entries** (`shared/<name>/`) capture modifiers reusable across many styles — for example `+ black-and-white` (`saturation = "none"`, clearing `colour-harmony`, `palette` and `colour-temperature`; when combined with a `look`, `look` keeps structural contrast/surface tokens while achromatic pixel chroma overrides `look` hues), `+ low-key`, or `+ transparent-cutout`.

## 5. Mixing

Mixing blends two or three `cdsi` entries into a new trial in `cdse` (with `from` recording what came from whom) rather than linking them dynamically. Like pastiche or mood-board synthesis, a convincing mix needs one governing visual grammar rather than an average of incompatible crafts:

- **Can lie in between:** continuous tonal, spatial and optical controls — `light-quality` (`soft`/`hard` → `mixed`), `light-key`, `colour-temperature`, `saturation`, `contrast`, `shot-size`, `focal-length`, `depth-of-field`, `focus` (`crisp` / `soft-focus`), `negative-space`, and accent balance within `palette`.
- **Must be taken whole from one parent:** `medium`, `shading`, `linework`, `stylisation`, `projection`, `look`, `colour-harmony`, `aspect`, `camera-angle`, `background` and `text-in-image`. Averaging `photograph` with `print`, `cel-shaded` with `photoreal`, or `isometric` with `fisheye` produces uncanny hybrids (unless the deliberate choice is `medium = "mixed-media"` or `collage`).
- **Compatible `choices`:** `texture`, `light-direction`, `light-source` and `composition` may combine values across parents only when they agree with the chosen `medium` and `shading` parent (for example, never pairing `clean` with `film-grain`, `symmetrical` with `asymmetrical`, or conflicting illuminants).
- **What usually goes wrong:** competing signatures cancelling each other out into blandness; uncanny surface-to-edge clashes (photoreal pores under flat ink outlines); and palette soup from dumping two parent palettes together instead of taking colour structure from one and temperature or a single accent from another.
- **New `character` and `signature`:** never concatenate both parents' `signature` lines. Write one fresh `character` list and one coherent `signature` for the new entry; record the debt in `from`.
- **How one adjective moves fields (example: `"warmer"`):** shifts `colour-temperature` toward `warm`, nudges `light-source` from `overcast`/`fluorescent` toward `golden-hour`/`tungsten`, steers `palette` toward amber/ochre/terracotta accents, softens `light-quality` slightly (`soft`), and drops `clinical`/`stark` from `character`.

## 6. Together with others

| Partner | What must agree | What may contrast on purpose |
|---|---|---|
| `cdsl` (look) | `look` ground/accent hues, light/dark polarity and overall contrast feel | Picture `palette` may stay natural or muted alongside a bright UI accent |
| `cdsb` (brand) | Core brand colours (when `look` carries them), `never` taboos and restraint | Editorial pictures may use natural skin/world hues absent from the brand ramp |
| `cdsf` (faces) | Lighting key/direction, `medium`, `shading` and `stylisation` (face and world match) | Sharp focal face over blurred `shallow` environmental background |
| `cdsm` (motion) | `aspect`, visual crispness/grain and `character` pacing (calm vs energetic) | Slow camera drift over high-contrast still texture |
| `cdsg` (graphics) | Shared `look`, `colour-temperature` and margin/breathing room when paired | Natural `photograph` images paired with crisp `geometric` diagrams |
| `cdsp` / `cdsd` (pages, decks) | `aspect`, `negative-space` for overlaid text, and light/dark `light-key` fit | Rich `texture` image against clean typographic grids |
| `cdst` / `cdsh` (tone, humour) | `character` register (earnest, stark, playful) and `text-in-image` policy | Dry deadpan `cdst` caption against exaggerated `stylised` or ironic picture |
| `cdss` (stories) | Visual `setting`, atmosphere, and `never` fit story beats | Restrained, quiet imagery during high-stakes `conflict` |
| `cdsk` (keynotes) | Stage-screen pictures inherit `look` contrast and `polarity` with `light-key` legible from the hall | Dramatic high-contrast backdrop behind a sparse minimalist slide deck |

## 7. Invented sample

> **Invented sample** — `sample` below is an illustration for this guide only. Do not create a folder under `entries/` or `shared/` without an approved review.

`entries/sample/entry.toml`:

```toml
contract = 1
about = "Quiet editorial daylight photography of hands and tools at real work."
state = "draft"

[fields]
character = ["quiet", "tactile", "unposed", "muted"]
signature = "Soft window light raking across worn surfaces with fine shadow grain and uncropped working hands."
never = ["stock-smiles", "neon", "lens-flare"]
medium = "photograph"
shading = "photoreal"
linework = "none"
stylisation = "photorealistic"
texture = ["film-grain", "matte"]
light-quality = "soft"
light-direction = ["side"]
light-source = ["window"]
colour-harmony = "natural"
saturation = "low"
contrast = "normal"
shot-size = "medium-close"
camera-angle = ["eye-level"]
depth-of-field = "shallow"
text-in-image = "none"
```

`entries/sample/words.md` (short excerpt):

> Show work in progress rather than finished poses. Surfaces carry honest wear; keep backgrounds lived-in rather than staged like a showroom.

`entries/sample/examples/window-grain/example.toml`:

```toml
contract = 1
shows = ["texture", "light-quality", "saturation"]
like = true
note = "Copy the fine shadow grain, gentle window falloff and muted greens; ignore the square crop and ceramic cup."
```

## 8. This form follows ...

- **Structured image prompt & caption schemas:** BRIA FIBO / VGL (`style_medium`, `lighting`, `aesthetics`, `photographic_characteristics`, `background_setting`, `text_render`), Ideogram 4.x JSON (`medium`, `aesthetics`, `lighting`, `color_palette`), Black Forest Labs FLUX JSON & Unified Style (`medium`, `color_palette`, `lighting`, `camera`, `aspect_ratio`), OpenAI GPT-Image prompting (`materials`, `background`, constraints), Google Nano Banana (`aspect_ratio`, transparent `background`, `text-in-image`), and VigoZhao `style.json` (`CORE` fidelity anchors and `avoid`).
- **Open metadata & design standards:** Schema.org `VisualArtwork` and `ImageObject`, IPTC Scene and Digital Source Type NewsCodes, EXIF CIPA DC-008 (`FocalLengthIn35mmFormat`, `LightSource`, `Contrast`, `Saturation`, `Sharpness`), Design Tokens Format Module 2025.10, and W3C CSS Color 4.
- **Craft, connoisseurship and perception:** Oliva & Torralba's Spatial Envelope (`character`, `texture`, `negative-space`), Morelli (`signature`), Wölfflin (`shading`, `linework`), Caricature (`signature`, `stylisation`), StudioBinder (`shot-size`, `camera-angle`), Wikipedia lighting, colour and projection references, and darktable (`color balance rgb`, `grain`).

**Where it departs and why:**
- **No scene objects, bounding boxes or prompt prose:** FIBO's `objects` / `short_description`, Ideogram's `compositional_deconstruction` / `bbox`, and BFL's `subjects` describe one picture's content (`the order`), whereas `cdsi` describes reusable HOW (`CONCEPT.md`).
- **Disentangled style axes:** replaces monolithic `art_style` / `style` strings with `shading`, `linework`, `stylisation` and `texture` so sublevels and mixes can shift one craft axis cleanly.
- **Family field names:** uses `aspect` (matching `cdsg` and `cdsd`, rather than `aspect_ratio`) and `palette` (matching `cdsl`, rather than `color_palette`), links shared UI tokens via `look`, and puts model syntax (`--ar`, `--no`, `complexity`, token limits) into model profiles instead of `form.toml`.
- **No camera exposure mechanics or model flags:** shutter speed, ISO, f-numbers, seeds and samplers do not transfer across illustration and 3D renders or belong to generators or model profiles.
