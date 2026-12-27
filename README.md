# Sharp sign stability for two branches measured in a common norm

Atsuo Sadahiro · [ORCID](https://orcid.org/0009-0007-0245-0426) · Verification package v1.0.0 · 27 December 2026

[Hexagon 2612.09252v1](https://hexagonmath.org/2612.09252v1)

The paper studies the interval on which all admissible norms preserve a strict comparison of two analytic branches. This archive includes the submitted main.tex, the 40 files under anc/, and instructions for reproducing the numerical checks.

## Reproduce the checks

Use Python 3.12 with NumPy 2.3.5, SciPy 1.17.0 and python-flint 0.9.0. Keep assertions enabled. From the extracted archive root, run

```sh
sha256sum -c SHA256SUMS
python anc/replay.py
```

The driver uses a temporary copy. It checks 810 constructed triples against 12,150 ball inequalities, computes 60 finite-scale brackets and two sign checks, and audits the reported bounds. It compares the tables and log byte for byte with the archived outputs. The release run is recorded in replay.log.

## Optional regeneration of branch inputs

The standard run uses archived branch inputs. To regenerate these in a temporary copy and compare the result, use Bash from the extracted archive root.

```bash
set -e
work=$(mktemp -d)
cp -R anc/verification/branch "$work/"
(cd "$work/branch" && python extract.py)
cmp "$work/branch.csv" anc/verification/branch.csv
```

To build the article, run `pdflatex -no-shell-escape main.tex` twice with the required LaTeX packages installed.

ChatGPT was used extensively in the mathematical development, drafting and verification code. These internal computations do not constitute independent review of the proof or software.

© 2026 Atsuo Sadahiro. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit the author, link the license and indicate changes.
