# cdsi: design, images

**How still pictures look.**

| | |
|---|---|
| Family | design (`cds`, content design system): what is made to last and what generators draw from |
| Letter | `i`, images |
| Belongs here | picture styles: essence, medium, rendering, surface, light, colour, framing and optics |
| Serves | image generators (`cgsi`), and other generators that make or place pictures (`cgs`) |
| Border | exact graphics (`cdsg`); virtual actor faces (`cdsf`); shared visual tokens (`cdsl`); brand marks (`cdsb`); motion and cuts (`cdsm`); anything made per request (`cgs`) |

## Layout

| Path | Holds |
|---|---|
| [form.toml](form.toml) | what can be decided for image styles |
| [guide.md](guide.md) | how to describe, mix and coordinate an image style, and where the form comes from |
| [entries/](entries/README.md) | one folder per entry (`entry.toml`, `words.md`, `examples/`); nested folders are sublevels |
| [shared/](shared/README.md) | descriptions combined with any entry (`entry + shared`) |

`cds check .` checks this repository; `cds` comes from <https://git.corbet.ch/corbet-design/cln-cds>.

The layout is the same in every category (`cds/docs/LAYOUT.md`), based on `cds/docs/CONCEPT.md` and `cds/docs/LOOP.md`.
