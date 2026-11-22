# Website

The site in `docs/` is published to [eande171.github.io/kestrel](https://eande171.github.io/kestrel/). It has a landing page and a play page, both plain HTML, CSS and JavaScript.

## Play page
`docs/play/` holds the game. A Web Worker (`engine-worker.js`) loads `kestrel_web.wasm` and `model.kstn`, quantizes the network to int8 and answers the page's two questions: the legal moves and status for a move list, and Kestrel's reply. Everything runs in the visitor's browser.

The three strengths are time limits: Instinct barely looks ahead, Careful thinks for half a second a move and Strong for about two and a half, reaching around depth 5. GitHub Pages cannot send the headers browser threads need, so it searches on one thread.

## Building locally
```powershell
.\scripts\build_web.ps1                                  # builds the WebAssembly engine into docs/play/
.\scripts\build_web.ps1 -Model runs/big6/model.kstn      # also swaps the model the page plays with
D:\chess-venv\Scripts\python.exe -m http.server 8765 --directory docs
```

The script builds from inside `engine/web` so Cargo picks up `engine/.cargo/config.toml`, which turns on WebAssembly SIMD. Without it the engine falls back to a much slower kernel.

## Publishing
`.github/workflows/pages.yml` publishes `docs/` on every push to `main` that touches it or the engine. It builds `kestrel_web.wasm` from source, so only the model is committed. The repository's Pages source must be set to GitHub Actions.

The landing page reads Kestrel's ratings and record live from `lichess.org/api/user/KestrelChess` (cached for ten minutes in the visitor's browser), falling back to the numbers written into the page if Lichess cannot be reached.
