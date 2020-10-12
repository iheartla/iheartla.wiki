I❤️LA depends on Python 3.x and several modules. You can install the modules via `pip`:

    pip3 install tatsu regex wxpython PyMuPDF
    ## For development, also install:
    pip3 install graphviz cppyy

or install the [Poetry](https://python-poetry.org/) dependency manager and run:

    poetry install --no-root --no-dev
    poetry shell

If you are developing I❤️LA, the test suite needs a working C++ compiler and, optionally, the Graphviz graph visualization software (`brew install graphviz`).
