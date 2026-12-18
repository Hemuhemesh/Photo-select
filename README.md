# Photo Select

These are the client photo-selection pages and the studio's culling screen. They're hosted on GitHub Pages, and the backend is a Google Apps Script web app.

| File | What it is |
|---|---|
| `index.html` | Client page. The link you send looks like `https://<you>.github.io/<repo>/?g=<code>` |
| `studio.html` | Your Culling Studio (asks for your PIN) |
| `config.js` | **The only file you edit.** Paste your Apps Script `/exec` URL here |

Photos stay in Google Drive. Selections, limits and requests are saved by the Apps Script.

The pages don't use Google sign-in, so they open the same way whether someone is signed into one Google account, several, or none.
