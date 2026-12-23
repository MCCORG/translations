# MCCompanion translations

All the text of the MCCompanion app and mccompanion.net, in every language. Anyone can help.

## Helping out

1. Fork this repo.
2. Edit the file for your language. For a new language, copy the English file.
3. Open a pull request. We read every change before it goes live.

## Files

| Folder | What | English file |
|---|---|---|
| `app/` | The app | `app/app_en.arb` |
| `site/ui/` | Buttons, menus and labels on mccompanion.net | `site/ui/en.json` |
| `site/` | A few pages on mccompanion.net made for one language | `site/en.json` |

## Rules

- Only change the values. Keys stay as they are.
- Leave placeholders like `{name}` and `{count}` alone.
- Keep `**bold**` and `[links](/path)`. Translate the words, not the path.
- If the app shows a button in English, like **Start Broadcasting**, keep it in English.
- In `site/`, `slugs` are page addresses: short, lowercase, words joined with dashes.
- Machine translation is fine as a start, but read it through. A wrong translation is worse than none.

## How it gets into the app and the site

The app and the site both pull this repo in as a submodule called `translations`. Every night a GitHub Action in each of them checks for changes here. If there are any, it opens a pull request:

- In the app, it also runs `flutter gen-l10n` and stops if a language is missing a key.
- In the site, it first does a full build.

Merge that pull request and you're done. The site goes live right away. The app gets it with the next release.

To do it straight away, run "Update translations" under Actions in the app or site repo.

## New text

Add the English, then the same key in every language. In the app, a key missing from even one language stops the update.

### App

1. Add the key to `app/app_en.arb`, with an `@key` entry holding a `description`, and `placeholders` if it has any.
2. Add the same key to the other 15 `app/app_*.arb` files.
3. Merge it here. The app gets a pull request the next night.
4. In the code: `AppLocalizations.of(context)!.yourKey`.

To use the key right away, run this in the app repo and commit `translations` and `lib/l10n` along with your code:

```
git submodule update --remote translations
flutter gen-l10n
```

### Site

1. In the component: `const tx = useT();` and then `tx("Your text")`. With a value: `tx("{count} servers", { count })`.
2. Add `"Your text": "Your text"` to `site/ui/en.json` and the translation to every other `site/ui/*.json`.
3. Merge it here. The site gets a pull request the next night. Until then the text shows in English, so nothing breaks.

On the site, the English text is the key. If you change the English in the code, change it in every `site/ui` file too, or the translation disappears.

### New language

- App: copy `app/app_en.arb` to `app/app_<code>.arb`, set `@@locale` and translate everything. The app picks it up on its own, language menu included.
- Site: every language already has a file in `site/ui/`. An empty value means it is not translated yet, so fill those in. The language shows up in the site menu by itself once 80% is done. Until then the rest stays in English.

The site picks the language from the browser. Search engines always get the English version.
