# Results

Every change was tested with matches at equal time per move, usually 80 games at 1 second a move, and promising results were run again before being kept. Elo figures are rough: 80 games leave about ±70 points of uncertainty.

## Models
All at 1 second per move against `rep` (6 blocks of 64 channels, trained on 20 million game positions).

| Model | Data | Match | Top move = Stockfish | Mistake suite loss |
|---|---|---|---|---|
| rep, 6x64 | 20M game positions | | 42.2% | 0.214 |
| games6, 6x64 | 87M game positions, endgames x3 | 24-2-14 | 42.9% | 0.213 |
| evals6, 6x64 | games6 data plus 30M Stockfish evaluations | 30-5-5 | 45.1% | 0.110 |
| evals10, 10x96 | same as evals6 | 28-5-7 | 47.7% | 0.126 |

The Stockfish evaluations made the difference: they halved the damage on real game mistakes, where three times more game data alone barely moved anything. evals10 is more accurate but about three times slower per position, so at equal time evals6 played slightly better and stayed the bot's model.

Later runs, all 6x64:

| Model | Change | Result |
|---|---|---|
| big6 | evals6 trained further with a second set of Stockfish evaluations | 51.6% against evals6 over 160 games; better on every offline measure. Now the bot's model |
| ctrl6 | big6 trained a further 300k steps | no better than evals6 |
| se6 | big6 plus squeeze and excitation | 53% against ctrl6, slightly worse on the mistake suite; not adopted |
| distill6 | trained against evals10's predictions | about equal to evals6 |
| tiny 2x32 | distilled from evals6 for a cascade | same top move as evals6 61% of the time, 4 times faster; cascade not pursued |

## Search and speed
| Change | Result |
|---|---|
| Forcing move extensions | 22-4-14 |
| Endgame tuning | 20-5-15, mates about 10% faster |
| Check extensions | 20-7-13 |
| Evaluating leaves one at a time | 21-8-11 |
| Rust engine instead of Python | about one ply deeper in the same time |
| int8 network with AVX-VNNI | 29-4-7, about twice as fast |
| Faster int8 kernels and policy head | about twice as fast again, same moves |
| Late move reductions | 53.4% over 160 games, about a third of a ply deeper |
| Adaptive width by policy coverage | 50% over 120 games, not adopted |
| Opening memory, first 30 moves only | no effect |
| Whole game replay against the same opponent | wins every game against bots that repeat their moves |

## Against Stockfish
With the early `rep` model and the Python search, against Stockfish capped at `UCI_Elo` levels (200 ms a move). This scale is not the same as a Lichess rating.

| Kestrel setting | Estimate (95% range) |
|---|---|
| Top move only | about 1410 |
| Depth 3 | 1693 (1639 to 1748) |
| Depth 4 | 1975 (1906 to 2044) |
| Depth 5 | 2158 (2060 to 2254) |
| Depth 6 | 2357 (2260 to 2455) |

## On Lichess
The bot's live ratings are on [its profile](https://lichess.org/@/KestrelChess). In November 2026 it reached about 2100 rapid and 1980 blitz, beating most bots rated below 2000.
