# Minimum density for differences in admissible tuples

This repository contains two computational archives for the minimum-density problem for admissible tuples of size $k \geq 2$. Each archive includes Python verification scripts, numerical certificates, coverage tables, and mathematical notes.

An admissible tuple omits at least one residue class modulo every prime. The problem asks how sparse a set of positive integers can be if it contains at least one positive difference from every admissible $k$-tuple. The accompanying manuscripts give the value $1/Q(k)$ for both lower asymptotic density and lower Banach density, where

$$
Q(k) = \max\{q \in \mathbb{N} : \varphi(q) < k\}.
$$

Here $\varphi$ is Euler's totient function. The programs check the numerical certificates and the coverage of the finite ranges. The mathematical reductions and the argument for the infinite range require separate review.

## Choose an archive

Both archives are self-contained and include the same consolidated table, `coverage-all-k.csv`. Extract them into separate writable directories. Keep each archive's scripts, tables, and logs together.

| Download | Directory after extraction | Distinguishing material |
| --- | --- | --- |
| [proof-k-ge-2.zip](./proof-k-ge-2.zip) | `all-k-proof/` | Includes `upper41/finite-bounds.pdf` and tighter numerical assertions in `bounds40/verify40var.py`. |
| [upper41-union.zip](./upper41-union.zip) | `upper41-union/` | Includes the supplementary note `restricted32.md` and two top-level checks for the case $k=32$, `verify_restricted32.py` and `audit_digits32.py`. |

To inspect the results without running code, open `coverage-all-k.csv` in either extracted directory. Each row gives the endpoints of a range, the value of $Q$, the minimum density, and a source file. The top-level README in each archive provides a detailed guide in Chinese.

## Reproduce the computations

Use Python 3.10 or later with NumPy. Run the commands below from the directory containing `verify_union.py`. Use a fresh working copy because the scripts rewrite tables and logs. Keep Python assertions enabled and leave `PYTHONOPTIMIZE` unset.

```sh
python -m pip install numpy
```

### Quick check

```sh
python -B verify_union.py --tables-only
```

This mode reads the three supplied component logs, reruns the supplementary checks for $k=32$, independently recomputes $Q(k)$ by a totient sieve, and rebuilds `coverage-all-k.csv`. It skips the three component runs. Both archives passed this check with Python 3.12.14 and NumPy 2.3.5 on Windows.

### Full verification

```sh
python -B verify_union.py
```

The driver first runs `bounds40/verify_all.py`, `final32/check_all.py`, and `upper41/verify_all.py`. Each component writes a `verification.log` in its own directory. The driver then performs the supplementary checks and rebuilds the coverage table. To reproduce both sets of checks, run the command separately in each extracted directory.

### Expected output

Both modes end with the following line on success.

```text
Combined checks passed for k >= 2.
```

The table contains **239 finite intervals** covering all 2,211,839 integers from 2 through 2,211,840 without gaps or overlaps. The final row points to `upper41/tail/large.md` for the analytic argument starting at 2,211,841. Use the top-level table for the combined result. Tables in subdirectories describe individual stages of the computation.

## File integrity

Compare the SHA-256 digest of each downloaded ZIP with the value below. Each archive also includes a `SHA256SUMS` manifest for the extracted files. Check that manifest before rerunning the scripts.

```text
1b00588d32acdaa59b2cea5b6cb231991d852e64a63cc6f62fb42453ad7fc3d6  proof-k-ge-2.zip
d60bdd45259215e53dd405a863daa5e316372328ab1826b963958d27f10bc661  upper41-union.zip
```

## Citation

> *Minimum density for differences in admissible tuples* [computational package]. GitHub, 2026. https://github.com/mathma-code/admissible-tuples-difference-density

For reproducibility, cite the specific Git commit you used and name the archive or archives you ran. The two original ZIP files are available together in [commit `3b6b570`](https://github.com/mathma-code/admissible-tuples-difference-density/tree/3b6b5709ba2f0478f3cbba1f95af3aea60e73598).
