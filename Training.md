# Training

## Setup
Rust (stable, MSVC toolchain on Windows) and Python 3.13. The Python environment is large (about 4.5 GB, mostly PyTorch), so it lives outside the repo:

```powershell
python -m venv D:\chess-venv
D:\chess-venv\Scripts\python.exe -m pip install torch --index-url https://download.pytorch.org/whl/cu128
D:\chess-venv\Scripts\python.exe -m pip install -r python\requirements.txt
cd engine
cargo build --release
```

## Data
The prep tool streams a Lichess monthly file over HTTP, decompresses it on the fly, filters games and stops once it has enough positions. The full monthly file is around 30 GB, but only the part that is read gets downloaded.

```powershell
.\engine\target\release\kestrel.exe prep `
  --input https://database.lichess.org/standard/lichess_db_standard_rated_2026-10.pgn.zst `
  --out data/shards_2026-10 --positions 20000000 --shards 16 --min-elo 1800
```

Run `kestrel.exe` with no arguments for every option (rating threshold, minimum time control, plies skipped, opening position cap and so on). A local `.pgn` or `.pgn.zst` file works too.

The Lichess evaluation database (`lichess_db_eval.jsonl.zst`, 22.5 GB, about 418 million positions with Stockfish analysis, CC0) adds positions with an engine score:

```powershell
.\engine\target\release\kestrel.exe prep-evals --input D:\chess-data\lichess_db_eval.jsonl.zst `
  --out D:\chess-data\evals --positions 30000000 --keep-percent 8
```

It keeps a random `--keep-percent` of lines (`--skip-percent` skips the lines an earlier run kept), takes each position's deepest analysis, and stores Stockfish's best move and its score, converted to an expected score with Lichess's win model from the side to move's view.

Records are 48 bytes: the board as 32 bytes of 4-bit piece codes, side to move, castling rights, en passant file, result, move, ply, both ratings, repetition count, halfmove clock, a flags byte (1 means the next byte holds an engine score) and the engine's expected score from 0 to 255. Older 44 byte shards still load.

## Training
One command starts a run, and the same command resumes it from the latest checkpoint:

```powershell
.\scripts\train.ps1 -Run runs/big6 -Data D:\chess-data\games_2026-10,D:\chess-data\evals --max-hours 4
```

- Any `train.py` option can follow the script options, for example `--max-steps 300000 --eval-every 20000 --patience 6`.
- Records with an engine score train the value head towards that score, spread into win, draw and loss chances of q², 2q(1-q) and (1-q)² for an expected score q. Game records use the result. Both train the policy on their move.
- `--endgame-weight 3` samples positions with `--endgame-pieces` (12) or fewer pieces three times as often.
- `--init <checkpoint>` starts from another run's weights, `--teacher <checkpoint> --distill 0.5` blends a teacher's predictions into the targets, and `--se` adds squeeze and excitation to each residual block.
- Data larger than `--gpu-data-gb` (2.5) stays in system memory, pinned up to `--pin-gb` (6). Pinning more than that can leave CUDA in an error state.
- `-Quiet` halves the GPU duty cycle and caps the batch at 512; `--duty 0.7` gives finer control.
- To stop cleanly, create an empty `STOP` file in the run folder or press Ctrl+C. If Python crashes, the script restarts it after 30 seconds.

Training stops on `--max-steps`, `--max-hours` (cumulative across resumes) or when held out loss has not improved for `--patience` evaluations, and a `DONE` file records why. Each run folder holds `log.csv`, `eval.csv` (held out loss, accuracy and a short match against the baseline), `events.log` and `checkpoints/`.

Before a long run, stop Windows from sleeping: the script asks Windows to stay awake, but set "Make my device sleep after" to Never as well.

## Export
```powershell
$env:PYTHONPATH = "python"
D:\chess-venv\Scripts\python.exe -m kestrel.export_onnx --run runs/big6
D:\chess-venv\Scripts\python.exe -m kestrel.export_weights --run runs/big6
```

`export_onnx` writes `model.onnx` and checks it against PyTorch (`--int8` also writes a quantized copy). `export_weights` writes `model.kstn`, the format the Rust engine, the bot and the website load, with batch norm folded into the convolutions.

## Comparing models
```powershell
D:\chess-venv\Scripts\python.exe -m kestrel.compare_models --a runs/big6/model.onnx --b runs/evals6/model.onnx `
  --seconds 1.0 --eval-shard D:\chess-data\evals2\val_000.bin
```

For candidate A against reference B this reports agreement with Stockfish on held out positions, the mistake suite, won endgames from random positions, and a match at equal time per move. In Rust, `kestrel net-match --weights a.kstn --b-weights b.kstn --int8 --games 80` plays a faster match.

The mistake suite (`python/kestrel/suites/mistakes.jsonl`) holds positions from Kestrel's own games where its move lost at least 0.15 expected score by Stockfish's judgement. New games add to it with `python -m kestrel.mistakes --pgn games.pgn --player KestrelChess`.

`python -m kestrel.resistance` measures how well a search holds lost positions, and `python -m kestrel.stockfish_match` rates a model against Stockfish at several `UCI_Elo` levels (unpack Stockfish into `tools/stockfish-19/`, which git ignores).
