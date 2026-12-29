# PolyTerm-Themes

Themes for [PolyTerm](https://github.com/pipedream-studios/PolyTerm), made by its users. A theme sets
PolyTerm's colours and icons together, for Dark, Light or both.

| Theme | Variants | Author |
|---|---|---|
| [C64](themes/c64) | Dark and Light | PolyTerm contributors |
| [Nord](themes/nord) | Dark | PolyTerm contributors |
| [Phosphor](themes/phosphor) | Dark and Light | PolyTerm contributors |
| [Plum](themes/plum) | Dark and Light | PolyTerm contributors |
| [PolyTerm Outline](themes/polyterm-outline) | Dark and Light | PolyTerm contributors |
| [Prism](themes/prism) | Dark and Light | PolyTerm contributors |
| [Solarized Light](themes/solarized-light) | Light | PolyTerm contributors |

Nord, PolyTerm Outline and Solarized Light were built into PolyTerm up to version 1.2.0. To keep using one
of them in a later version, install it here.

## Installing a theme

This needs a PolyTerm v1.3.0 or later.

1. In PolyTerm, choose **View → Theme → Manage Themes…** and open the **Browse** tab. It lists the themes
   in this repository.
2. Choose **Install** next to the theme you want, then **Use** to switch to it.

If a theme changes here after you installed it, the same tab offers **Update…**.

**Themes with image icons** (PNG or SVG files, such as [Tabler Example](examples/tabler-example)) need a
PolyTerm release that reads them. 1.3.0 and older don't: they give such a theme the default icons.

On a computer that can't reach GitHub, zip the theme's folder, such as `themes/plum`, on one that can.
Then bring the zip over and choose **Import from Zip…** in the same window.

## Terminal schemes

A terminal colour scheme sets a terminal's background, text, cursor and selection colours and its 16 ANSI
colours. PolyTerm has 11 built in; these are extra.

| Scheme | Author | Licence |
|---|---|---|
| [C64 Dark](schemes/c64-dark) | PolyTerm contributors | MIT |
| [C64 Light](schemes/c64-light) | PolyTerm contributors | MIT |
| [Phosphor Dark](schemes/phosphor-dark) | PolyTerm contributors | MIT |
| [Phosphor Light](schemes/phosphor-light) | PolyTerm contributors | MIT |
| [Prism Dark](schemes/prism-dark) | PolyTerm contributors | Apache-2.0 |
| [Prism Light](schemes/prism-light) | PolyTerm contributors | MIT |

**Installing one** needs a PolyTerm release that has terminal schemes (after 1.4.0). In **Manage Themes**,
switch **Browse** to **Terminal schemes** and choose **Install**, or use **Get more…** next to the scheme
list in **View → Terminal Appearance**. A theme that names one of these schemes installs it with the theme.
Older PolyTerm versions don't list schemes, and keep listing the themes as before.

## Examples

These show how to build a theme. They aren't in the Browse list: copy one as a starting point.

| Example | Shows |
|---|---|
| [Fonts Example](examples/fonts-example) | A theme that sets the font |
| [Tabler Example](examples/tabler-example) | A theme with SVG image icons |

## Adding your own

See [CONTRIBUTING.md](CONTRIBUTING.md). You can use your theme in PolyTerm straight away, without waiting
for your pull request.

## Licence

The [MIT licence](LICENSE) covers this repository's own files: this README, the contributing guide and the
check. **Each theme is under its own licence,** in a `LICENSE.txt` in its folder, and PolyTerm shows the
licence's name next to the theme. The licences accepted here are MIT, ISC, BSD-2-Clause, BSD-3-Clause,
Apache-2.0, CC0-1.0 and CC-BY-4.0. See [CONTRIBUTING.md](CONTRIBUTING.md#licences).
