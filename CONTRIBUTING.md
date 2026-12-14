# Contributing

# Before making any changes ✋
## Edit the userscript, not `src/`

**In this fork, `deleteDiscordMessages.user.js` is the source.** It is the file that people install, so edit it directly.

- Edit `deleteDiscordMessages.user.js` in the top directory.
- Do **not** run `npm run build` or `npm start`. The build reads `src/index.js` and writes the result to `deleteDiscordMessages.user.js`. It would put the old `src/` code back, and your changes would be lost.
- The `src/` folder is an older copy and does not match the userscript. Leave it alone.
- `npm run lint` and `npm test` read `src/` only, so they do not check the userscript. Use this to check the userscript for syntax errors:

  ```
  node --check deleteDiscordMessages.user.js
  ```

- Do not change the version in the userscript header. It is easier to change it for a release.

## Sending changes to the original project

The original project takes changes to `src/` only. If you want to send a fix upstream, port the change into `src/` first, and test it there. Do not mix that work into this fork.

## Oddities about this project

> This is NOT your typical javascript App, so this project has a few oddities:

- Do NOT add external dependencies or libraries.  
  The only allowed dependencies are related things that run during build and testing.
  The script itself should't import or load anything external.
  The reason for this is security, if the user has to audit external packages we're doomed.

- Do NOT use Prettier.  
  This project has to stay fairly short in order to be auditable in a short amount of time.
  For that reason some parts of the code favor compactness instead of consistency of indentation.


-------------------------------------------------------------------------------

# Testing your changes locally

In this fork you do not compile. The userscript is the code that runs.

1. Open the userscript in your userscript manager (Tampermonkey or Violentmonkey).
2. Replace its contents with your edited `deleteDiscordMessages.user.js`.
3. Save, then reload the Discord tab.

You can alternatively test manually:

Copy the contents of `deleteDiscordMessages.user.js` and paste it directly into your browser console on the Discord tab.

For a quicker loop, point the userscript manager at the local file and let it watch the file for changes.

----------------------------------------------------------------
