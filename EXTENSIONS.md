# Writing extensions for Hypermaterial

An extension is one JSON file with a script inside. Drop it onto Hypermaterial for Windows (as `.hmx`) and it is on the phone.

There are two kinds:

| | `"kind": "live"` | `"kind": "deep"` |
| --- | --- | --- |
| When it applies | at once | with a restart |
| Android's settings | the harmless ones: all of `system` and a list from `secure` and `global` | every one, except those that would lock the owner out |
| Look and behaviour of apps | no | colours, sizes, switches, numbers and texts of every app and of Android |
| Apps and parts of apps on or off | no | yes, except the core of the system |
| The interface (home, lock screen, look) | yes | yes |
| Hears events | `screen`, `charge`, `hour`, `night`, `app` | `start`, `option`, `own` |
| Permission | none | a slider on the phone itself; it cannot be given from the PC |

## The script

```js
function run(hm) {
  if (hm.phone.hour < 21) return {};
  return { set: [{ setting: ['secure', 'night_display_activated', '1'] }] };
}
```

`run` says how things **should be**, not what to do. Hypermaterial compares that with what is, writes down the old values and changes the difference. Whatever you no longer ask for goes back to what it was. You never have to undo anything.

`hm` holds:

- `event`, `value`: why you were asked, for example `hour` and `21`
- `options`: what the owner has chosen, by `key`
- `own`: what the owner has changed in the editor (only with `"every": true`)
- `state`: what you returned as `state` last time
- `phone`: `sdk`, `night`, `battery`, `charging`, `hour`, `minute`, `weekday` (0 is Sunday), `width`, `height`, `density`, `language`

You may return:

- `set`: a list of
  - `{ setting: ['system' | 'secure' | 'global', name, value] }`
  - `{ resource: [package, 'color/name', '#ff336699'] }`, also `dimen/…` (`'24dp'`), `bool/…`, `integer/…`, `string/…` (deep only)
  - `{ app: [package, 'part or empty', true | false] }` (deep only)
- `interface`: `{ look, home, lock }`
- `state`: anything up to 8000 characters

The script is plain JavaScript in a sealed process: no network, no files, no Android, and four seconds of time. A mistake in it changes nothing.

## The file

```json
{
  "id": "my-extension", "code": 1, "name": "1.0", "api": 1, "kind": "live", "needs": 18,
  "title": { "en": ["My extension"], "de": ["Meine Erweiterung"] },
  "about": { "en": ["One sentence."], "de": ["Ein Satz."] },
  "events": ["hour"],
  "options": [{ "key": "from", "type": "slider", "title": { "en": ["From"] }, "value": 21, "min": 0, "max": 23, "step": 1 }],
  "script": "function run(hm) { … }"
}
```

Kinds of options: `switch`, `slider`, `choice`, `colour`, `text`. While writing, keep the script in its own file, put `"script": "@my.js"` and put it in at the end.

## What no extension can do

- change the program code of an app, or read its data
- give permissions to other apps
- switch off debugging, the screen lock, or what keeps the phone reachable

If the phone does not start properly three times in a row after a deep change, all deep changes are taken back, even before it is unlocked.
