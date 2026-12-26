# IrisGram Resources

Public resources served to IrisGram Desktop at runtime. Everything here is
fetched by the app itself; nothing here needs a build to change.

## Layout

```
values/langs/<lang>/Shared.json   interface translations, one file per language
rc/desktop2.json                   remote config: badges, channels, donation details
```

The client fetches translations from

```
https://cdn.jsdelivr.net/gh/AperturePrism/IrisGramResources@main/values/langs/<lang>/Shared.json
```

and the remote config from

```
https://cdn.jsdelivr.net/gh/AperturePrism/IrisGramResources@main/rc/desktop2.json
```

with `raw.githubusercontent.com` as a fallback for the remote config.

## Translations

The client prefixes every key with `ayu_` and overwrites the matching entry of
`Telegram/Resources/langs/lang.strings`, so a translation that contradicts the
client's own English would silently replace it. Every file here is therefore
checked against `lang.strings`: a value is kept only when it still reproduces
the client's English after the runtime's placeholder conversion
(`%1$d` → `{count}`, `%2$s` → `{item2}`, …) and the branding substitution
(`AyuGram` → `IrisGram`, `Radolyn Labs` → `AperturePrism`).

Keys that cannot be reconciled are left out of the file, which keeps the
client's compiled English in place rather than a stale upstream wording. When
`lang.strings` changes, the affected files must be regenerated and re-checked
the same way.

`_PC` suffixed keys apply to desktop only, `_Android` suffixed keys are ignored
by the client, and the plural forms `_zero` / `_one` / `_other` map onto the
`#zero` / `#one` / `#other` entries of `lang.strings`.

## Remote config

`rc/desktop2.json` carries the extera badge rosters (`developers`,
`officialChannels`, `supporters`, `supporterChannels`, `customBadges`) and the
donation details shown in the support box. The client polls it hourly and
falls back to the `raw.githubusercontent.com` copy when the CDN is unreachable.

Both copies are served from this repository, so a change takes effect once the
CDN has picked it up — jsdelivr serves a branch from its cache, so a new
commit is not necessarily visible at once. The `raw.githubusercontent.com` copy
has no such delay.

## Licence

GNU General Public License v3.0 or later, matching IrisGram Desktop.
