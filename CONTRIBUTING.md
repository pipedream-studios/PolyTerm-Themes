# Adding a theme

1. **Make a folder:** `themes/<id>/`, with a `theme.json`, a `LICENSE.txt` and, only if your theme has its
   own icons, an `icons.json` and an `icons/` folder. [Plum](themes/plum/theme.json) is a complete example
   of colours, and [Tabler Example](examples/tabler-example) of image icons. The
   [examples](examples) aren't published to Browse: put your theme in `themes/`, not there.
2. **Try it in PolyTerm:** zip the folder and import it with **View → Theme → Manage Themes… → Import from
   Zip…**. The window lists anything PolyTerm can't use. Importing again replaces the theme at once, so
   you can keep adjusting it.
3. **Open a pull request** with your theme's folder and a row for it in the README's table. Add a
   screenshot of each variant to the pull request's text, not to the repository. If your theme has image
   icons, the screenshots should show them, on Dark and on Light.
   Once it is merged, a workflow publishes it for PolyTerm's Browse tab, which takes a few minutes.

The format is described in PolyTerm's
[docs/themes.md](https://github.com/pipedream-studios/PolyTerm/blob/main/docs/themes.md) and
[docs/icon-sets.md](https://github.com/pipedream-studios/PolyTerm/blob/main/docs/icon-sets.md).

## Rules

A check runs on every pull request, using PolyTerm's own theme loader. Your theme needs:

- **An ID** of 1 to 64 characters, only `a-z`, `0-9` and `-`. It is also the folder's name.
- **A `name`** that no other theme has, and an **`author`**, which can be a nickname.
- **A licence,** [below](#licences).
- **Nothing that PolyTerm would drop or ignore,** such as a misspelt colour name or text with too little
  contrast.
- **No other files** in its folder than `theme.json`, `LICENSE.txt`, `icons.json` and the images in `icons/`.
  No links.
- **A `theme.json`** of at most 32 KiB, as UTF-8 text without a byte order mark.

Please also:

- **Set every colour that Plum sets.** The check only looks at what a theme sets, and PolyTerm's own
  colours may be hard to read on your backgrounds.
- **One theme per pull request.**

## Image icons

An icon can be a PNG or an SVG file instead of paths or text. It needs a PolyTerm version that reads
them: 1.3.0 and older give such a theme the default icons.

- **Where.** In `icons/`, directly: no other folders. `icons.json` names each file, such as
  `"protocol.ssh": { "image": "icons/ssh.svg" }`. Give `{ "dark": …, "light": … }` instead of one file name
  if an icon needs a different picture on each variant.
- **File names.** Up to 64 letters, digits, hyphens, underscores and dots, ending `.png` or `.svg`, not
  starting with a dot. Two names can't differ only in case.
- **Sizes.** A file is at most 128 KiB, and all of a theme's different files together at most 1 MiB. A PNG is
  at most 256 by 256 pixels, and **64 × 64** is a good size (96 × 96 to stay sharp on high-resolution
  screens), square, with a transparent background. All the themes together may take at most 20 MiB, so
  that Browse keeps working for everyone: keep your files small.
- **SVG.** PolyTerm draws a bounded part of SVG itself, and refuses a file with anything outside it
  (`<image>`, `<text>`, `<foreignObject>`, links to other files, and more). The check tells you which element or
  property it was. The list is in [PolyTerm's icon sets
  guide](https://github.com/pipedream-studios/PolyTerm/blob/main/docs/icon-sets.md#svg-files).
- **`currentColor`.** An image keeps its own colours. In an SVG, draw the parts that should follow the
  theme in `currentColor`, and they take the text colour. Icons that use it, such as Tabler's, work on
  Dark and Light without a second file.
- **Look at both variants.** Nothing checks that a full-colour icon can be read on Dark and on Light. Open
  your theme on each, at the sizes people use, before you ask for a review.
- **PNG files must decode.** The check reads each one's structure and pixel data, so a file that was cut
  short or damaged fails here instead of showing a blank icon.

## Terminal schemes

A terminal scheme is its own item here, not part of a theme, so anyone can install it with any theme.

1. **Make a folder:** `schemes/<id>/`, with a `scheme.json` and a `LICENSE.txt`, and nothing else.
   [Prism Dark](schemes/prism-dark/scheme.json) is an example. The format is in PolyTerm's
   [docs/themes.md](https://github.com/pipedream-studios/PolyTerm/blob/main/docs/themes.md#terminal-schemes).
2. **Try it in PolyTerm:** zip the folder and import it with **Manage Themes… → Import from Zip…**. It appears
   in **View → Terminal Appearance** and in the connection editor.
3. **Open a pull request** with the folder, a row in the README's schemes table, and a screenshot of a terminal
   in the scheme in the pull request's text.

The check holds a scheme to these rules:

- **An ID** like a theme's (1 to 64 of `a-z`, `0-9` and `-`), which is also the folder's name. It can't be a
  theme's ID, because both are published as `<id>.zip`.
- **A `name`** that no other scheme here and no built-in PolyTerm scheme has (such as Nord or Dracula),
  an **`author`**, and a **licence**, as for themes ([below](#licences)).
- **Every colour:** `foreground`, `background`, `cursor`, `selection` and 16 `ansi` colours, each written
  `#RRGGBB`.
- **Readable text:** the foreground on the background needs a contrast of at least 4.5:1. The 16 colours
  aren't checked, but look at each on the background, especially yellow on a light one.
- **A `scheme.json`** of at most 32 KiB, as UTF-8 text without a byte order mark.

**A theme can name a scheme** as a variant's `suggestedTerminalScheme`: a built-in one, or one in `schemes/`,
written exactly as its `name`. Installing the theme from Browse then installs the scheme too. The check fails
a theme that names a scheme that is in neither place.

## Licences

This repository's own files (the README, this guide and the check's workflow) are under the
[MIT licence](LICENSE). **Each theme is under its own licence,** and opening a pull request doesn't change
that: it says what the author allows.

- **`LICENSE.txt`** in the theme's folder holds the licence's text, as UTF-8 text of at most 64 KiB. For
  anything that isn't yours, such as icons from a pack, it also holds that pack's copyright notice and
  licence, and says where the files came from. [Tabler Example's](examples/tabler-example/LICENSE.txt) is an
  example.
- **`"license"`** in `theme.json` names it as one or more of these SPDX identifiers: `MIT`, `ISC`,
  `BSD-2-Clause`, `BSD-3-Clause`, `Apache-2.0`, `CC0-1.0` and `CC-BY-4.0`. Join several with `AND` or `OR`,
  such as `MIT AND CC-BY-4.0`.
- **Nothing else is accepted,** and nothing that forbids changes or commercial use. Only submit colours and
  icons that you made, or whose licence is one of these. Copy the files unchanged if the licence asks for
  that, and say where they came from in the pull request.

## Running the check yourself

This is optional, and needs git and the .NET 10 SDK:

```bash
git clone https://github.com/pipedream-studios/PolyTerm.git
cd PolyTerm
dotnet run --project tools/ThemeCheck -- <path to your theme's folder>
```

For a terminal scheme, or a theme that names one in this repository, give the schemes folder too:

```bash
dotnet run --project tools/ThemeCheck -- --schemes <path to this repository>/schemes <path to this repository>/themes
```
