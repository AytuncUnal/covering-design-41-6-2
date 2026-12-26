# A covering design with 58 blocks: C(41,6,2) ≤ 58

58 blocks of 6 points, chosen from 41 points, such that every one of the 820 pairs of points lies inside at least one block.

Permanent copy on Zenodo, for citing: [10.5281/zenodo.25629998](https://doi.org/10.5281/zenodo.25629998) (always opens the newest version)

| | Blocks |
|---|---|
| This design | **58** |
| Best value listed on the [Covering Repository](https://coveringrepository.com) on 25 December 2026 | 59 (Anastasios Tampakis, 15 November 2008) |
| Lower bound in the La Jolla Covering Repository data | 56 |

So 56 ≤ C(41,6,2) ≤ 58. This is an improved upper bound. It is not a proof that 58 is the smallest possible.

## Check it yourself

Only Python 3 is needed.

```sh
python verify.py 41 6 2 C_41_6_2_58.txt
python verify2.py 41 6 2 C_41_6_2_58.txt
```

`verify.py` collects every covered pair and counts what is missing. `verify2.py` was written differently: it walks through all 820 pairs and looks for a block containing each one.

## How it was found

By an AI-assisted computer search, on 25 December 2026. The search software is not public. The result can be checked without it.

## Prior work

The listed value was looked up by hand on 25 December 2026. No earlier design with 58 blocks was found in a search of the web, GitHub and open Zenodo records on the same day. Not every paper could be opened, so please open an issue if you know of one.

## Files

- `C_41_6_2_58.txt`: the design, one block per line, points numbered from 1.
- `verify.py`, `verify2.py`: the two checkers.
- `CITATION.cff`: how to cite this design.
- `SHA256SUMS.txt`: checksums of the files. `sha256sum -c SHA256SUMS.txt` tests them all at once.
- `LICENSE`, `LICENSE-DATA.txt`, `LICENSE-CODE.md`: the licences.

## Licence

Free for noncommercial use, with credit. The design and the texts are under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). The Python checkers are under the [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0). For commercial use, please [open an issue](https://github.com/AytuncUnal/covering-designs/issues) first. Copies released before this version came with the MIT licence, which still applies to those copies.
