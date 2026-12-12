# pizza-pos-mic

Mic popup page for the Pizza POS voice ordering button.

The POS runs inside an Apps Script iframe, which cannot use the microphone. The "สั่งอาหาร" button opens this page as a top-level window (`window.open`). It listens with the Web Speech API (`th-TH`), sends the recognised text back to the POS with `postMessage`, then closes.

- Static, no build, no data stored, no secrets.
- Sends text only to the origin passed in `#o=` and only if it matches an Apps Script user-content origin (`https://n-*-script.googleusercontent.com`) and `window.opener` exists.
- Served by GitHub Pages from `main` (root).
