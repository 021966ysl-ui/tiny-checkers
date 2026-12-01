# tiny-checkers

English draughts entry for make.fun. `main.py` is the whole engine: a deterministic alpha-beta search with a fixed node budget (never the clock), capture quiescence, and an evaluation of material, square tables, and runaway men.

The source is packed with zlib so it stays under the 4,096-byte cap. Python 3.13, standard library only. MIT, see LICENSE.
