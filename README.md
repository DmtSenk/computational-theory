# SHA-256 from Scratch in Python

Computational Theory assessment, Winter 26/27 (ATU).
This repository implements the SHA-256 hash function from the
[Secure Hash Standard (NIST FIPS 180-4)](https://doi.org/10.6028/NIST.FIPS.180-4) using [Python](https://www.python.org/) and [NumPy](https://numpy.org/doc/stable/).

## Contents

| Path | Description |
|------|-------------|
| `problems.ipynb` | Main notebook: Problems 1 to 6 |
| `requirements.txt` | Python dependencies |
| `AGENTS.md` | Agent instructions (required by the assessment) |

## Setup

Requires Python 3.10 or later.

```bash
git clone https://github.com/DmtSenk/computational-theory.git
cd computational-theory
pip install -r requirements.txt
```

## Running the notebook
The notebook runs in [Jupyter](https://jupyter.org/). Start it with:

```bash
jupyter notebook problems.ipynb
```

Then choose **Kernel → Restart & Run All**.

## Overview of the problems

- **Problem 0:** GitHub Issues. Each problem is tracked on the [issues page](https://github.com/DmtSenk/computational-theory/issues).
- **Problem 1:** Representing SHA-256 Data.
- **Problem 2:** SHA-256 Bitwise Operations.
- **Problem 3:** Generating the SHA-256 Constants.
- **Problem 4:** Padding and Parsing Messages.
- **Problem 5:** The SHA-256 Compression Function.
- **Problem 6:** Complete SHA-256.

## Author
Dmytro Senyk