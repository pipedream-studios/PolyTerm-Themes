# Adding a theme

1. **Make a folder:** `themes/<id>/`, with a `theme.json` and, only if your theme has its own icons, an
   `icons.json`. [Plum](themes/plum/theme.json) is a complete example to start from.
2. **Try it in PolyTerm:** zip the folder and import it with **View → Theme → Manage Themes… → Import from
   Zip…**. The window lists anything PolyTerm can't use. Importing again replaces the theme at once, so
   you can keep adjusting it.
3. **Open a pull request** with your theme's folder and a row for it in the README's table. Add a
   screenshot of each variant to the pull request's text, not to the repository.

The format is described in PolyTerm's
[docs/themes.md](https://github.com/pipedream-studios/PolyTerm/blob/main/docs/themes.md).

## Rules

A check runs on every pull request, using PolyTerm's own theme loader. Your theme needs:

- **An ID** of 1 to 64 characters, only `a-z`, `0-9` and `-`. It is also the folder's name.
- **A `name`** that no other theme has, and an **`author`**, which can be a nickname.
- **`"license": "MIT"`**.
- **Nothing that PolyTerm would drop or ignore,** such as a misspelt colour name or text with too little
  contrast.
- **No other files** in its folder.

Please also:

- **Set every colour that Plum sets.** The check only looks at what a theme sets, and PolyTerm's own
  colours may be hard to read on your backgrounds.
- **One theme per pull request.**

## Licence

By opening a pull request you agree to publish your theme under the [MIT licence](LICENSE). Only submit
colours and icons that you made, or whose licence allows this. If they come from somewhere else, say
where in the pull request.

## Running the check yourself

This is optional, and needs git and the .NET 10 SDK:

```bash
git clone https://github.com/pipedream-studios/PolyTerm.git
cd PolyTerm
dotnet run --project tools/ThemeCheck -- <path to your theme's folder>
```
