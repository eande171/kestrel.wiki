# Kestrel Wiki

**Kestrel** is a small neural network chess engine. This wiki is the reference for working on it; the [README](https://github.com/eande171/kestrel) has the short version and the [website](https://eande171.github.io/kestrel/) explains it for everyone else.

## Pages
- [[Training]]: preparing Lichess data, training a network, exporting it
- [[Engine]]: the Rust engine, its search, the UCI modes and the baseline engine
- [[Lichess Bot]]: setting up a bot account, the config file, running it directly or in Docker
- [[Website]]: the play page, the WebAssembly build and how the site is published
- [[Results]]: what every experiment did to Kestrel's strength

## Layout
```
engine/          Rust: board wrapper, data prep, network inference, search, UCI modes, WebAssembly crate in engine/web
python/kestrel/  encoding, model, training, export, evaluation, Lichess bot
python/tests/    encoding checks and an end to end bot test against a mock Lichess
scripts/         train.ps1, build_web.ps1 and play.ps1
docs/            the website, published to GitHub Pages
docker/          Dockerfile and compose files for the bot
data/, runs/     training data and run folders (not committed)
```
