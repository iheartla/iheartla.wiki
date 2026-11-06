> ℹ️ These instructions are for the command line compiler and GUI or for development. The [browser-based GUI](https://iheartla.github.io/iheartla/) and compiler needs no installation.

You can find releases on the GitHub [release page](https://github.com/iheartla/iheartla/releases). The following instructions are for running from source.
The current language (with local functions, modules, derivatives, and meshes) is on the `mesh` branch.

I❤️LA needs Python 3.10 or later and the modules listed in `pyproject.toml`: TatSu 5.15.1 exactly (its parsers are generated with it, and other TatSu versions generate different code) and the third-party `regex` module, which `import iheartla` substitutes for `re` so that TatSu uses it.

### uv

Install [uv](https://docs.astral.sh/uv/) and run:

    uv run python -m iheartla --help

    ## with the GUI
    uv run --extra gui python -m iheartla

    ## For development, also install the test suite's dependencies
    uv sync --extra test --extra viz

### pip

    python3 -m venv .venv
    source .venv/bin/activate

    pip3 install -e .
    ## or, with the GUI
    pip3 install -e '.[gui]'
    ## For development, also install:
    pip3 install -e '.[gui,viz,test]' pyinstaller

If you are developing I❤️LA, the test suite needs a working C++ compiler and, optionally, the Graphviz graph visualization software (`brew install graphviz`). See `.github/workflows/test.yml` for the C++ setup (Eigen 3.4 and autodiff) the tests use.

## Output dependencies

To use the generated code you will need:

* Python: NumPy and SciPy; [autograd](https://github.com/HIPS/autograd) for [derivatives](Derivatives); `iheartla/mesh/Python` on the path for [meshes](Mesh-Modules)
* C++: Eigen; [autodiff](https://github.com/autodiff/autodiff) for derivatives; [LBFGSpp](https://github.com/yixuan/LBFGSpp) for optimization; `iheartla/mesh/Cpp/include` for meshes
* MATLAB: MATLAB or Octave
* LaTeX: a TeX distribution with `xelatex` and `pdfcrop`
