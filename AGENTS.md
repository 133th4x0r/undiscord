# Agent guide for this repository

Personal fork of **undiscord**: a single-file userscript that deletes Discord messages.

## The most important rule

**`deleteDiscordMessages.user.js` in the repository root is the source. Edit only that file.**

- `src/` is an old copy of the code and is kept only in case. Do not edit it. Do not copy code from it. Do not use it as a reference for current behavior.
- The file that users install is `deleteDiscordMessages.user.js`. Change it directly.

## Do not run the build

`npm run build`, `npm start` and `npm run watch` read `src/index.js` and write the output over `deleteDiscordMessages.user.js`. That puts the old `src/` code back and loses the current work.

`npm test` runs the build, so do not run it in this fork. `npm run lint` checks `src/` only, so it does not check the userscript.

## How to check a change

```
node --check deleteDiscordMessages.user.js
```

This finds syntax errors. To test behavior, install the file in Tampermonkey or Violentmonkey and reload the Discord tab. You can also paste the file into the browser console on the Discord tab.

Do not start a deletion on a real Discord channel or DM unless the user asks for it.

## Version numbers

The version appears in two places in the userscript and they must match:

- the `@version` line in the `==UserScript==` header
- `const VERSION = "..."` at the top of the IIFE

The value is also in `package.json` (`version`). Change these only for a release. Do not bump them for a normal change.

## Code conventions

- No external libraries in the userscript. The script must not import or load anything at runtime. Users must be able to audit it. Dependencies in `package.json` are for build and lint only.
- Do not add Prettier or reformat code. The file stays short so it can be audited. Match the style of the lines around your change, even if it is not fully consistent.
- Single quotes and semicolons. The code runs inside one IIFE in strict mode.
- Keep the existing section markers, such as `// ---- User interface ----`, and the `// ---- END Undiscord ----` marker at the end of the IIFE.
- Keep comments in English and short.
- Do not rename the selectors, element IDs or CSS class names (`#undiscord`, `#undicord-btn`, the `undiscord-*` body classes). The UI templates and the code depend on their exact values.

## Repository layout

| Path | Purpose |
| --- | --- |
| `deleteDiscordMessages.user.js` | The script. The only file to edit. |
| `src/` | Old code, used by the build only. Do not edit. |
| `build/` | Rollup helpers for the metadata block and string imports. Used by the build only. |
| `help/`, `images/` | Screenshots and assets for the docs. |
| `CONTRIBUTING.md` | The same rules, for humans. |

## Upstream changes

The original project (`victornpb/undiscord`) takes changes to `src/` only. If a fix must go upstream, port it into `src/` and test it there in a separate step. Do not mix that work into a change to the userscript.

## Git

- Branch `master` is the default. Do not push or open a pull request unless the user asks.
- A pre-commit hook (husky and lint-staged) lints `src/` only, so it does not check edits to the userscript.
- Keep `node_modules/` and `dist/` out of commits.
