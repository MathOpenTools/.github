<p align="center">
  <img alt="MathOpenTools"
       src="https://raw.githubusercontent.com/MathOpenTools/.github/main/assets/mathopentools-logo-text.png"
       width="480">
</p>

<p align="center">
  <b>Open mathematics. Powerful computation.</b><br>
  Open-source software for computational mathematics, exact arithmetic
  and number theory.
</p>

MathOpenTools brings [PARI/GP](https://pari.math.u-bordeaux.fr/) and the
[OEIS](https://oeis.org/) to the languages and tools you already use:
Python, R, Mathematica, Quarto and VS Code.

## Mathematical computing

Exact arithmetic and number theory, from Python and from R.

| Project | What it is | Install | Docs |
| --- | --- | --- | --- |
| [ER2](https://github.com/MathOpenTools/ER2) | Python with mathematics built in, powered by PARI/GP | `pip install er2` | [site](https://mathopentools.github.io/ER2/) |
| [RPari](https://github.com/MathOpenTools/RPari) | R interface to PARI/GP with persistent sessions | `pak::pak("MathOpenTools/RPari")` | [site](https://mathopentools.github.io/RPari/) |

## OEIS

Data, b-files and code for the On-Line Encyclopedia of Integer Sequences.

| Project | What it is | Install | Docs |
| --- | --- | --- | --- |
| [oeis-tools](https://github.com/MathOpenTools/oeis-tools) | OEIS from Python: metadata, b-files, plots, citations | `pip install oeis-tools` | [site](https://mathopentools.github.io/oeis-tools/) |
| [oeis-tools-R](https://github.com/MathOpenTools/oeis-tools-R) | OEIS from R | `install.packages("oeis.tools")` | [CRAN](https://cran.r-project.org/package=oeis.tools) |
| [OEIS.R](https://github.com/MathOpenTools/OEIS.R) | OEIS pages from R: sequences, references, plots | `devtools::install_github("MathOpenTools/OEIS.R")` | [site](https://mathopentools.github.io/OEIS.R/) |
| [oeis-code](https://github.com/MathOpenTools/oeis-code) | OEIS sequences coded in Python | `pip install oeis-code` | [site](https://mathopentools.github.io/oeis-code/) |
| [OEIS-Mathematica](https://github.com/MathOpenTools/OEIS-Mathematica) | OEIS data in Mathematica | paclet | [site](https://mathopentools.github.io/OEIS-Mathematica/) |

## Integrations

Run and highlight mathematical code in documents and editors.

| Project | What it is | Install | Docs |
| --- | --- | --- | --- |
| [ER2-ENGINE](https://github.com/MathOpenTools/ER2-ENGINE) | ER2 cells in Quarto documents | `quarto add MathOpenTools/ER2-ENGINE` | [site](https://mathopentools.github.io/ER2-ENGINE/) |
| [PARI-GP-ENGINE](https://github.com/MathOpenTools/PARI-GP-ENGINE) | PARI/GP cells in Quarto documents | `quarto add MathOpenTools/PARI-GP-ENGINE` | [site](https://mathopentools.github.io/PARI-GP-ENGINE/) |
| [ER2-VSCODE](https://github.com/MathOpenTools/ER2-VSCODE) | ER2 language support for VS Code | from source | [README](https://github.com/MathOpenTools/ER2-VSCODE#readme) |

## Principles

- **Exact results**: integers and rationals stay exact, with no rounding.
- **Tested**: every project runs its tests in continuous integration.
- **Documented**: each project has its own guide and examples.
- **Open**: MIT or GPL licences, developed in the open.

## Contributing

Bug reports, ideas and pull requests are welcome. Each repository has its
contributing guide, and the
[code of conduct](https://github.com/MathOpenTools/.github/blob/main/CODE_OF_CONDUCT.md)
applies to all of them.
