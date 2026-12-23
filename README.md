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
| `site/` | mccompanion.net pages in other languages | `site/en.json` |

## Rules

- Translate the text, keep the keys. Only change the values.
- Keep placeholders exactly as they are: `{name}`, `{short}`, `{count}` and so on.
- Keep `**bold**` and `[links](/path)` markers. Translate the text inside them, not the link path.
- Keep button names that the app shows in English, like **Start Broadcasting**, unless the app shows them translated in your language.
- In `site/`, `slugs` are the page addresses. Use short lowercase words with dashes, in your language.
- No machine translation without reading it through. A wrong translation is worse than none.
