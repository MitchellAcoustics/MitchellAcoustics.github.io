# My Personal Website

[![Quarto Publish](https://github.com/MitchellAcoustics/quarto-website/actions/workflows/publish.yml/badge.svg)](https://github.com/MitchellAcoustics/quarto-website/actions/workflows/publish.yml)

## Environment management

Python, R and their packages are managed together with [pixi](https://pixi.sh)
(`pixi.toml`, locked in `pixi.lock`). Quarto itself is installed separately.

```bash
pixi install              # create the environment in .pixi/
pixi run preview          # quarto preview, using the environment's Python and R
pixi add r-<package>      # add an R package (conda-forge)
pixi add --pypi <package> # add a Python package from PyPI
```

## Building the website

To build the website, run the following command:

```bash
quarto render --profile production
```
