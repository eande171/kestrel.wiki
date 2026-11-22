# Engine

The Rust crate in `engine/` holds everything that runs at play time: the board, network inference, the search and the UCI modes. The same code is compiled natively for the bot and to WebAssembly for the website.

## Commands
```powershell
.\engine\target\release\kestrel.exe net-uci --weights model.kstn --int8        # the network search as a UCI engine
.\engine\target\release\kestrel.exe net-search --weights model.kstn --int8 --fens positions.txt --seconds 1
.\engine\target\release\kestrel.exe net-match --weights a.kstn --b-weights b.kstn --int8 --games 80 --seconds 1
.\engine\target\release\kestrel.exe net-bench --weights model.kstn --int8      # time one network evaluation
.\engine\target\release\kestrel.exe perft 6                                     # move generation check
```

`net-uci` supports `go movetime`, `go depth`, `go infinite` with `stop` (used for pondering) and `searchmoves`, plus the `Randomness` and `Seed` options. It prints `info depth D score S nodes N` and `bestmove`.

## The network
A residual convolutional network: a stem, 6 residual blocks of 64 channels, a policy head that scores every move as a product of query and key vectors for its from and to squares, and a value head that predicts win, draw and loss. The input is 21 planes of 8 by 8: pieces, side to move, castling rights, en passant, and repetition.

With `--int8` the residual trunk and the policy head's convolution run in 8 bits: weights per output channel, activations scaled per layer. On CPUs with AVX-VNNI one evaluation takes about 0.2 ms; on AVX2-only CPUs about 0.5 ms; WebAssembly uses SIMD128 pair kernels. All three give identical results, and the top move agrees with the float network on about 96% of positions.

## Search
- Negamax with alpha-beta over the policy's top 6 moves, with the value head scoring the leaves. Moves are tried in policy order, except the best move from the previous, shallower search goes first.
- Iterative deepening with a deadline: it stops a depth it would probably not finish, judging by how much longer each depth took than the one before.
- Forcing moves: up to 3 captures or promotions outside the top moves are always searched, and a leaf reached by a capture, promotion or pawn push to the seventh rank keeps following forcing replies until the position is quiet. Checks extend the search by a ply, twice at most.
- Late move reductions: the 4th to 6th quiet moves at a node are searched a ply shallower with a minimal window, and searched again at full depth only if they beat the best move so far.
- Endgame tuning: a small mop-up bonus for driving a lone king to the edge, a penalty for draws when Kestrel is clearly winning, and a small material term once a position is decided, so it converts instead of shuffling.
- Network outputs are cached by position, so transpositions, deepening and the next move's search reuse them.

## Baseline engine
```powershell
.\engine\target\release\kestrel.exe play --depth 3
.\engine\target\release\kestrel.exe uci --depth 3
```

A deliberately weak material only alpha-beta engine, used early on to measure the network. Its UCI mode also accepts `state` (FEN, status, repetitions and legal moves) and `children` (one line per legal move with the resulting position), which the Python tools use so they never need their own move generator.

## Python search
`python -m kestrel.uci` runs the original Python search with ONNX Runtime as a UCI engine. The Rust engine replaced it in the bot and on the website, but it still serves the Python evaluation tools.
