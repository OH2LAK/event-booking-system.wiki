# Languages

One event can be offered in several languages at the same time. The guest chooses the language; it is remembered on the booking so every later email to that guest is in the same language.

Built-in languages: English (`en`), Finnish (`fi`), Swedish (`sv`), Norwegian (`no`), Danish (`da`), Icelandic (`is`), Estonian (`et`), Latvian (`lv`), Lithuanian (`lt`), Polish (`pl`), German (`de`), Spanish (`es`), Portuguese (`pt`), Italian (`it`), French (`fr`), Dutch (`nl`), Greek (`el`), Ukrainian (`uk`), Czech (`cs`) and Hungarian (`hu`). Russian and Belarusian are deliberately not included.

> The built-in translations were machine-drafted and **not reviewed by native speakers**. Before a real event, have the privacy notice and the emails checked in each language you enable.

## Turn it on

1. Setup page → **Event setup** → group *Languages*.
2. **Enabled languages**: comma-separated codes, for example `en,fi,sv`. **Default language**: one of the enabled codes.
3. Save. When more than one language is enabled, a language switcher appears on the booking pages, the public list and the privacy notice.

The language is chosen in this order: `?lang=xx` in the address, then the browser's `Accept-Language` header, then the default language. No cookie is set. Links such as `https://booking.example.org/?lang=fi` can be shared or printed.

## What is translated

* Booking form, public list, form messages, price lines, the privacy notice and the emails to guests: built-in texts, editable in the **Translations** card.
* Event content you typed yourself (event name, location, dates, check-in text, announcement, day labels, extra nights, meal package, room type names, extras, camper and tent information, price disclaimer): enter it per language in **Translations → Event content**.
* Not translated: the admin panel, the report tool and emails to the organizer. They stay in English.

## Correcting or adding translations

Small corrections: edit them in the Translations card. They are stored in the database and override the built-in text. Larger improvements are welcome as pull requests: the texts are plain JSON files in `src/locales/` (one flat file per language, keys in the same order as `en.json`). `npm run check-locales` validates them, and `npm run export-locales` / `import-locales` convert to and from a CSV for translators. See [Development](Development).
