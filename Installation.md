> ℹ️ These instructions are for the command line compiler and GUI or for development. The [browser-based GUI](https://iheartla.github.io/iheartla/) and compiler needs no installation.

You can find releases on the GitHub [release page](https://github.com/iheartla/iheartla/releases). The following instructions are for running from source.

I❤️LA depends on Python 3.x and several modules. You can install the modules via `pip`:

    pip3 install tatsu==4.4 regex wxpython PyMuPDF sympy
    ## For development, also install:
    pip3 install graphviz cppyy numpy scipy pyinstaller

or install the [Poetry](https://python-poetry.org/) dependency manager and run:

    poetry env use python3.8 # needed only if you installed poetry via Homebrew
    poetry install --no-root --no-dev
    poetry shell

**NOTE**: As of 2020-10-14, installing poetry via homebrew has a bug whose workaround is to type `poetry env use python3.8` before you run `poetry install --no-root --no-dev`.
This situation may have changed.

or via [Anaconda](https://www.anaconda.com/products/individual) or [Miniconda](https://docs.conda.io/en/latest/miniconda.html).
Miniconda is faster to install. (On Windows, choose the 64-bit Python 3.x version. Launch the Anaconda shell from the Start menu and navigate to this directory.)
Then:

    conda env create -f environment-{cli,gui,dev}.yml
    conda activate iheartla-{cli,gui,dev}

Choose `environment-{cli,gui,dev}.yml` according to whether you only want the command line (`cli`), also the GUI (`gui`), or also the development test suite (`dev`).
To update an already created environment if the `environment.yml` file changes or to change environments, activate and then run `conda env update --file environment-{cli,gui,dev}.yml --prune`.

If you are developing I❤️LA, the test suite needs a working C++ compiler and, optionally, the Graphviz graph visualization software (`brew install graphviz` if you're not using conda).
