# Lichess Bot

`python -m kestrel.lichess_bot` plays Kestrel on Lichess through the Bot API. It uses only the Python standard library plus `numpy` and `onnxruntime`, searches with the Rust engine when a `model.kstn` sits next to the configured `model.onnx`, and reads all settings from a TOML file that lives outside the repo, so the token never does.

## Account setup
1. Create a new Lichess account for the bot. It must never play a game before the upgrade.
2. Signed in as the bot, create an API token with the "Play games with the bot API" (`bot:play`) scope at lichess.org/account/oauth/token/create, and save it in a text file on its own.
3. Upgrade the account to a bot. **This cannot be undone**, and the account can only ever play as a bot afterwards:
   ```powershell
   curl.exe -d '' https://lichess.org/api/bot/account/upgrade -H "Authorization: Bearer <token>"
   ```
4. Copy `bot.example.toml` to a folder of your choice, next to the token file, along with the exported `model.onnx` and `model.kstn`.

## Config file
The bot looks for the config in this order: `--config <path>`, the `KESTREL_BOT_CONFIG` environment variable, then `%APPDATA%\kestrel\bot.toml` on Windows or `~/.config/kestrel/bot.toml` on Linux. Relative paths inside it are resolved from the config file's folder.

| Section | Setting | Meaning |
|---|---|---|
| `lichess` | `token_file` | file holding only the token. `LICHESS_BOT_TOKEN` or `LICHESS_BOT_TOKEN_FILE` in the environment override it |
| `engine` | `model`, `threads` | ONNX model (the `.kstn` beside it is used for searching) and CPU threads |
| `engine` | `max_depth`, `width` | deepest search (up to 10) and moves searched at each step |
| `engine` | `randomness` | thousandths of a point; root moves this close to the best are picked at random |
| `engine` | `reserve_seconds` | seconds kept back from the clock for network lag |
| `engine` | `int8` | run the network in 8 bits, about twice as fast for the same moves |
| `engine` | `ponder` | keep searching on the opponent's time, so much of the next search is already done |
| `challenges` | `speeds`, `variants` | which time controls and variants to accept |
| `challenges` | `min_initial_seconds`, `max_initial_seconds`, `min_increment_seconds` | clock limits |
| `challenges` | `accept_rated`, `accept_casual`, `accept_bots`, `accept_humans`, `max_games` | who and how many |
| `challenges` | `allow_users`, `block_users` | if `allow_users` is not empty, only those usernames may challenge it |
| `chat` | `greeting`, `goodbye` | messages at the start and end of a game, empty to stay quiet |
| `matchmaking` | `enabled`, `idle_minutes` | challenge a random online bot after this many idle minutes |
| `matchmaking` | `time_controls`, `rated` | clocks to offer, such as `"5+3"`; each must be one of the accepted `speeds` |
| `matchmaking` | `max_rating_diff`, `cooldown_minutes` | only bots within this rating range, and not the same bot again within the cooldown |

## Running
```powershell
$env:PYTHONPATH = "python"
D:\chess-venv\Scripts\python.exe -m kestrel.lichess_bot --config C:\path\to\bot.toml
```

It checks the account has the BOT title, then listens for challenges. Games in progress are picked up again after a restart, and dropped connections reconnect on their own. Ctrl+C stops it, and `--no-matchmaking` turns matchmaking off for one run.

- Each side's first move gets at most 5 seconds, since Lichess aborts games whose first moves take too long.
- **Opponent memory** (`opponent_memory.json` beside the config): when Kestrel has beaten an opponent before and the game follows the same moves, it replays its winning moves instantly. It also avoids opening moves that lost to that opponent.
- **Matchmaking** cancels challenges left unanswered for 30 seconds, and learns from declines: bots that refuse bots, want casual games, or decline a time control are remembered in `refusals.json`. When Lichess rate limits challenges it pauses for 30 minutes, doubling up to 4 hours, while still accepting incoming challenges.
- **Only run one copy** per account: two copies fight over the same games.

`python/tests/test_lichess_bot.py` runs the whole bot against a local mock of the Lichess API, so it can be tested without an account.

## Docker
The bot is published as `ghcr.io/eande171/kestrel-bot`, built by `.github/workflows/docker.yml` whenever the bot or engine changes on `main` (tag `latest`) and for release tags such as `v1.0`.

```
docker/
├── compose.yaml
├── config/
│   ├── bot.toml          (token_file is ignored here; the token comes from the secret)
│   ├── model.onnx
│   └── model.kstn
└── secrets/
    └── lichess_token.txt
```

```bash
cd docker
sudo chown -R 1000:1000 config secrets && chmod 600 secrets/lichess_token.txt
docker compose pull && docker compose up -d     # or --build to build from the checkout
docker compose logs -f
```

- The token reaches the container as a Docker secret; it is never part of the image or the config folder.
- `config/` is mounted read write, so opponent memory and refusals survive restarts and image updates. Swap models by replacing the two model files and restarting.
- The container uses about 100 MB while searching and one CPU core during games. `docker/compose.casaos.yaml` sets a 512 MB limit and 1.5 cores.
- The engine is built for x86-64-v3 (AVX2) and picks the AVX-VNNI kernel at runtime where the CPU has it. For an older CPU, build with `docker compose build --build-arg TARGET_CPU=x86-64`.

### CasaOS
Import `docker/compose.casaos.yaml` as a custom app (App Store, then "+", then Install a customized app). It keeps the config in `/DATA/AppData/kestrel/config` and the token in `/DATA/AppData/kestrel/secrets/lichess_token.txt`, both owned by uid 1000, and updates with CasaOS's own update button.
