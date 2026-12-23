# MCCompanion translations

The text of the MCCompanion app and website, in every language we support. Anyone can help translate.

## How to help

1. Fork this repository.
2. Edit the file for your language, or copy the English file to start a new one.
3. Open a pull request. We review every change before it goes live.

## Files

| Folder | What | Source file |
|---|---|---|
| `app/` | The MCCompanion app | `app/app_en.arb` |
| `site/` | Pages on mccompanion.net written for one language | `site/en.json` |
| `site/ui/` | The buttons, menus and labels of mccompanion.net | `site/ui/en.json` |

## Rules

- Translate the text, keep the keys. Only change the values.
- Keep placeholders exactly as they are: `{name}`, `{short}`, `{count}` and so on.
- Keep `**bold**` and `[links](/path)` markers. Translate the text inside them, not the link path.
- Keep button names that the app shows in English, like **Start Broadcasting**, unless the app shows them translated in your language.
- In `site/`, `slugs` are the page addresses. Use short lowercase words with dashes, in your language.
- No machine translation without reading it through. A wrong translation is worse than none.

## How a change reaches users

This repository is the only place the text lives. The app and the website both include it as a git submodule called `translations`, pinned to one commit, so a change here does nothing until a maintainer pulls it in.

### App

1. In the app repository: `git submodule update --remote translations`
2. `flutter gen-l10n`. It reads `translations/app` and writes the Dart code to `lib/l10n`. `untranslated.json` must stay `{}`: every language needs every key.
3. Commit `translations` and `lib/l10n` together. The next release ships it.

CI runs `flutter gen-l10n` again and fails when `lib/l10n` does not match, or when a key is missing in a language.

New text in the app: add the key to `app/app_en.arb` and to every other language here first, then pull it in as above.

### Website

1. In the website repository: `git submodule update --remote translations`
2. Commit `translations` and push. Cloudflare builds and publishes it.

The website picks the visitor's language from the browser, and the language menu in the top bar lists every language that has a file in `site/ui/`. Any text without a translation shows in English. Search engines always get the English pages.

## Adding new text

Write the English first, then add the same key to every language. A key that is missing in one language breaks the app check, so never add English alone.

### In the app

1. Here, in `app/app_en.arb`, add the key and the English text. Add an `@key` entry with a `description`, and `placeholders` when the text has `{name}` style values.
2. Add the same key, translated, to the 15 other `app/app_*.arb` files.
3. Merge it to `main`. The next night the app gets a pull request with the new key, already generated.
4. In the app code, use it as `AppLocalizations.of(context)!.yourKey`.

To use the key before that pull request arrives, run this in the app repository and commit `translations` and `lib/l10n` with your code:

```
git submodule update --remote translations
flutter gen-l10n
```

### On the website

1. In the component, call `const tx = useT();` and write the English as `tx("Your text")`. Values go in as `tx("{count} servers", { count })`.
2. Here, add `"Your text": "Your text"` to `site/ui/en.json` and the translation to every other `site/ui/*.json`.
3. Merge it to `main`. The next night the website gets a pull request. Until then the new text shows in English everywhere, so nothing breaks.

The English text itself is the key. If you change the English in the code, change the key in every `site/ui` file too, or the translation stops showing.

### A new language

- App: copy `app/app_en.arb` to `app/app_<code>.arb`, set `@@locale` and translate every value. The app picks it up by itself, its language menu included.
- Website: copy `site/ui/en.json` to `site/ui/<code>.json` and translate the values. It shows up in the language menu by itself once it is merged.
