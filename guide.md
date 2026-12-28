# How to describe image styles

## 1. What this category decides, and its border

`cdsi` describes how still pictures look: essence, medium, rendering, shape, texture, light, colour, framing and optics.

Outside `cdsi`: exact graphics (`cdsg`); actor faces (`cdsf`); visual tokens (`cdsl`, via `look`); brand marks (`cdsb`); motion (`cdsm`); making/delivery (generators: models, seeds, formats, pixel sizes); one-off subjects (`the order`).

## 2. Where to start: `essence` and the next five

`essence` (`character`, `signature`, `never`) alone makes a usable entry. Viewers spot a style at a glance by surface/openness (Oliva & Torralba) and habitual edges/shadows (Morelli, Wölfflin). Put those hallmarks in `signature`, not praise.

Next, fill five fields: `medium` (`photograph`, `illustration`, `painting`, `3d-render`, ...), `shading` (`photoreal`, `cel-shaded`, `flat-fill`, `hatched`, ...), `texture` (`clean`, `film-grain`, `paper-tooth`, `brushstrokes`, ...), `light-quality` (`soft`, `hard`, `flat`, `mixed`), and `colour-harmony` (`natural`, `monochromatic`, `duotone`, `accent-highlight`, ..., or `saturation = "none"` for black-and-white).

## 3. How to describe one well

- **Fields** hold decisions a check or generator reads (`light-key`, `saturation`, `contrast`, `aspect`, `text-in-image`, `palette`).
- **`words.md`** holds motifs, clutter, material feel and colour restraint. Keep exclusions in `never`; write positive visible facts in `words.md` (`"empty walkway"`, not `"no crowds"`).
- **Craft over praise:** name materials, light direction, lens feel and grain instead of `"masterpiece"` or `"8k"`. Lead with medium and signature, quote exact lettering when allowed, and omit backdrop colours when `background = "transparent"`.
- **`examples/`** carry grain, brushwork, shadow falloff or grade (`shows = [...]` overrides those fields at its level and above). Pick one clear positive or negative (`like = false`) sample, keep `shows` narrow, and state in `note` what to copy or avoid and what to ignore.

## 4. Craft, why it works, and when to break it

- **Structure, not a filter:** style comes from consistent shading, linework, shape language and light rules, not grain or halftone pasted over ordinary pictures (`one-shot`, `claude-video-skills`). *Break it:* `mixed-media` or `collage`.
- **Separate subject and reserve accents:** the eye reads brightness, sharpness and contrast first; separate subject from ground by value, warm-against-cool or rim light (`light-direction = ["side", "backlit"]`), and keep `accent-highlight` hues off background props (`one-shot`, `santa-art-bible`, `most-satisfying`). *Break it:* hide a figure when concealment matters.
- **Depth, lead room and clean edges:** layer soft edge-cropped foreground, sharp subject and background; leave `lead-room` ahead of gaze or motion (`~1/3`+ width, starting point, `one-shot`). Keep key parts off borders (`~5%` starting margin, `one-shot`), avoid tangents, and crop people between joints (mid-thigh, mid-forearm). Compose `9:16` directly, clearing bottom/right UI on vertical video feeds (`one-shot`). *Break it:* trap a subject at an edge, or centre symmetrically.
- **Intentional lens and angle:** wide lenses close up bring energy (`~14–28 mm`), long lenses compress (`>=85 mm`), and normal lenses (`~35–50 mm`) look bland by habit at mid distance (starting points, `one-shot`). Stay near level (`~20–25°` starting ceiling); steep downward angles (`~35–45°` starting range) flatten and distance (`one-shot`, `claude-video-skills`). *Break it:* brief graphic top-downs, or `dutch-tilt` for unease or banking (`one-shot`).
- **Real lights, grounded darks and tonal range:** only real light sources glow (`claude-video-skills`); `low-key` spaces need floor, haze or structure catching falloff, not a black void (`one-shot`, `claude-video-skills`). Reserve pure white for light cores (`santa-art-bible`), watch near-white blowout (`> 25%` over brightness `215/255`) and black crush (`< 10/255`, starting points, `one-shot` `checks.py`), and keep gentle highlight roll-off for photos/3D vs ungraded colour for flat graphics (`one-shot`). *Break it:* intentional halation or glowing UI styles.
- **Three scales of detail and pattern scale:** `"minimal"` or `"stylised"` never means empty rooms or plastic; build big shapes, medium forms and fine grain/wear (`one-shot`, `claude-video-skills`), prevent pattern shimmer by keeping repeating stripes or tiles filtered or coarser than `~3–4 px` at view distance (starting point, `most-satisfying`), and keep real objects and `diegetic` signs authentic (`one-shot`). *Break it:* `flat-fill` graphics with `texture = ["clean"]`.
- **Value-safe, light-tested colour:** keep distinctions readable for colour-blind viewers (about 1 in 12 confuse red and green, `one-shot`) by pairing hue with value contrast and checking greyscale and colour-blindness simulations (red-green, blue-yellow). Keep background value/saturation from competing (capping both for pale/muted subjects, `most-satisfying`), account for how tinted light shifts base colours (warm keys push warm base colours orange and muddy mild blues unless compensated, `most-satisfying`; match interior fill tint to the real sky rather than hand-picking blue fills that over-tinted interiors by `15–60%` in `de-kat-windmill`), and judge swatches in scene light (`claude-video-skills`). *Break it:* monochrome or duotone wash.

## 5. Typical mistakes and how to spot them

| Mistake | What it looks like | How to spot it |
|---|---|---|
| Observer shot | Eye-level, mid distance, normal lens, centred | Check framing fields are not all defaults (`one-shot`) |
| Filter on ordinary art | Grain or halftone over generic light/shading | Strip texture in thought; check line, shading and colour hold (`one-shot`) |
| Softened scale words | `close-up` looks medium; `"at the edge"` drifts in | Check starting proportions: `close-up` head `~1/3–1/2` height, `extreme-close-up` `>=60%` width, edge in outer 10% (`>= 0.9` right, `<= 0.1` left) (`claude-video-skills`) |
| Subject merge / leak | Dark head on dark wall; `accent-highlight` on props | Check value/rim separation and reserved accent (`one-shot`, `santa-art-bible`) |
| Additive clutter | `"More striking"` adds unasked props | Cut extras in `words.md`; push contrast and silhouette (`one-shot`) |
| Empty sets & plastic | Bare floors, missing scale cues, smooth plastic | Zoom `100%`: check three-scale detail, scale cues, wear, contact (`one-shot`), real textures (`claude-video-skills`), `~3–4 px` shimmer (`most-satisfying`) |
| Symbols for things | Blank screens, title+icon posters, gibberish signs | Inspect signs, screens and real objects at `100%` (`one-shot`) |
| Mannequin poses | Stiff symmetry, mirrored hands/limbs, odd joints | Check asymmetric weight, varied hands and posture (`one-shot`) |
| Glow, blowout & crush | Unmotivated glow, washed pale walls, black voids | Audit lights/shadows (`claude-video-skills`, `one-shot`) and near-white (`>215/255`) / near-black (`<10/255`) shares (`one-shot` `checks.py`) |
| Wrong-size judging | Thumbnails hide flaws; `100%` misses gist | Check phone gist (`~360 px` starting width, `one-shot`) and `100%` + greyscale |

## 6. Sublevels and shared entries

- **Sublevels** (`entries/<name>/<sublevel>/`) adjust context while keeping `identity = true` fields (`essence`, `medium` group, `light-quality`, `look`, `colour-harmony`, `palette`, `projection`). Typical shifts: `light-key`, `light-source`, `shot-size`, `camera-angle`, `aspect`, `focus`, `negative-space`, `colour-temperature`, `text-in-image`. Put removed fields in `clear = [...]`.
- **Shared entries** (`shared/<name>/`) hold reusable modifiers: `+ black-and-white` (`saturation = "none"`, clearing `colour-harmony`, `palette`, `colour-temperature`; `look` keeps structure while pixels stay achromatic), `+ low-key`, `+ transparent-cutout`, `+ phone-vertical` (`aspect = "9:16"` recomposed for vertical framing, not cropped blind).

## 7. Mixing

Mixing blends two or three `cdsi` entries into a `cdse` trial (recording `from`) under one craft grammar:
- **In between:** `light-quality` (`soft`/`hard` → `mixed`), `light-key`, `colour-temperature`, `saturation`, `contrast`, `shot-size`, `focal-length`, `depth-of-field`, `focus`, `negative-space`, accent balance.
- **Whole from one parent:** `medium`, `shading`, `linework`, `stylisation`, `shape-language`, `projection`, `look`, `colour-harmony`, `aspect`, `camera-angle`, `background`, `text-in-image` (unless `mixed-media` or `collage`).
- **Compatible `choices`:** `texture`, `light-direction`, `light-source`, `composition` combine only when compatible with `medium` and `shading` (never `clean` + `film-grain`, or `symmetrical` + `asymmetrical`).
- **Avoid:** concatenating `signature` (write fresh `character` and `signature`), surface-edge clashes, and palette soup. Example (`"warmer"`): shifts `colour-temperature` toward `warm`, `light-source` toward `golden-hour`/`tungsten`, `palette` toward ochre/amber, softens `light-quality`, drops `clinical`/`stark`.

## 8. Together with others

| Partner | Must agree | May contrast on purpose |
|---|---|---|
| `cdsl` (look) | `look` ground/accent, polarity, contrast | Natural/muted `palette` beside bright accent |
| `cdsb` (brand) | Core colours (`look`), `never` taboos, restraint | Natural skin/world hues outside brand ramp |
| `cdsf` (faces) | Light key/direction, `medium`, `shading`, stylisation | Sharp face over `shallow` blurred background |
| `cdsm` (motion) | `aspect`, crispness/grain, `character` pacing | Slow drift over high-contrast still texture |
| `cdsg` (graphics) | Shared `look`, `colour-temperature`, margins | `photograph` images with `geometric` diagrams |
| `cdsp` / `cdsd` | `aspect`, `negative-space` for copy, `light-key` | Rich `texture` image against clean type grids |
| `cdst` / `cdsh` | `character` register, `text-in-image` | Deadpan `cdst` caption against `stylised` image |
| `cdss` (stories) | Setting, atmosphere, `never` fit story beats | Quiet imagery during high-stakes conflict |
| `cdsk` (keynotes) | `look` contrast, polarity, hall-legible `light-key` | Dramatic high-contrast backdrop behind sparse slides |

## 9. Invented sample

> **Invented sample** — illustration only; never create folders under `entries/` or `shared/`.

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
`entries/sample/words.md`: *Show work in progress rather than posed hands; surfaces carry wear.*

`entries/sample/examples/window-grain/example.toml`:
```toml
contract = 1
shows = ["texture", "light-quality", "saturation"]
like = true
note = "Copy fine shadow grain, soft window falloff and muted greens; ignore square crop and ceramic cup."
```

## 10. This form follows ...

- **Prompt schemas:** BRIA FIBO / VGL, Ideogram 4.x JSON, BFL FLUX JSON & Unified Style, OpenAI GPT-Image, Google Nano Banana, VigoZhao `style.json`.
- **Standards:** Schema.org `VisualArtwork` / `ImageObject`, IPTC Scene & Digital Source Type, EXIF CIPA DC-008, Design Tokens 2025.10, W3C CSS Color 4.
- **Craft & perception:** Oliva & Torralba, Morelli, Wölfflin, Caricature, StudioBinder, darktable; MIT code/skills from Imaginative Prompting (`https://github.com/Imaginative-Prompting/one-shot`, `https://github.com/Imaginative-Prompting/claude-video-skills`, `https://github.com/Imaginative-Prompting/santa-boss-fights`); CC BY 4.0 notes credited to Imaginative Prompting (`https://github.com/Imaginative-Prompting/most-satisfying-animation`) and `"De Kat windmill by Imaginative Prompting, CC BY 4.0"` (`https://github.com/Imaginative-Prompting/de-kat-windmill`).

**Where it departs:** keeps subjects/boxes in `the order`; splits `art_style` into `shading`, `linework`, `stylisation`, `shape-language` and `texture`; uses family names (`aspect`, `palette`, `look`); keeps model syntax (`--ar`, `--no`), exposure mechanics, seeds and samplers in generators/model profiles.
