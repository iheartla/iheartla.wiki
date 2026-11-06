# I❤️LA: Compilable Markdown for Math

I❤️LA is a compilable markdown for math. It can generate working code in various programming languages (C++, Python, MATLAB, and more to come) and LaTeX for expressions such as this:

```
∑_i a_i b_i
where
a ∈ ℝ^n
b ∈ ℝ^n
```

or this (adjacency matrix):

```
A_ij = { 1 if (i,j) ∈ E
         0 otherwise
where
A ∈ ℝ^(n × n)
E ∈ { ℤ × ℤ }
n ∈ ℤ
```

or this (Bezier curve evaluation):

```
[ t^3 t^2 t 1 ] [ -1  3 -3  1
                   3 -6  3  0
                  -3  3  0  0
                   1  0  0  0 ] P
where
t ∈ ℝ
P ∈ ℝ^(4 × d)
```

or this (a local function on a mesh, from [I❤️MESH](A-quick-example)):

```
K(v) = 2π - ∑_(f ∈ Faces(v)) θ_v,f where v ∈ V
```

The language has grown a lot since the 2021 paper: local functions, out-of-order definitions, modules, sets, derivatives, and meshes. See [Language changes since 2021](Language-Changes-Since-2021), or the one-page [LLM Reference](LLM-Reference).

If you encounter any bugs, please create an issue!

## How to use I❤️LA
There are three ways to use I❤️LA: on the command line, a desktop GUI, or entirely in a [web browser](https://iheartla.github.io/iheartla/). You can see many examples [here](https://iheartla.github.io/).

### On the web

Run it [here](https://iheartla.github.io/iheartla/).

### On the command line
The `-h` and `–help` parameters provide full usage information:
```
$ python3 -m iheartla -h
usage: __main__.py [-h] [-o {numpy,eigen,latex,matlab}] [--GUI]
                   [--regenerate-grammar]
                   [input ...]

The HeartLang Compiler

positional arguments:
  input                 The HeartLang files to compile.

options:
  -h, --help            show this help message and exit
  -o {numpy,eigen,latex,matlab}, --output {numpy,eigen,latex,matlab}
                        The output language
  --GUI                 Launch the GUI editor
  --regenerate-grammar  Disabled: regenerate parser rules with python -m
                        iheartla.la_grammar.update_parsers
```

`--regenerate-grammar` is disabled: regenerating the parsers whole would drop their hand-written rules. To change the grammar, see "Changing the grammar" in the repository's README.

The GUI will show up when the ```--GUI``` option is passed. In this case, if there's an input file, the GUI will load the file and compile the content automatically. On the command line, you can use ```-o``` option to specify output language like ```-o numpy```, ```-o eigen```, ```-o latex```, and ```-o matlab```. You can output more than one language using ```,``` as a separator; for example, ```-o numpy,eigen``` will generate both Numpy and Eigen code. If you don't use ```-o``` option, it will generate all output languages by default.

### A desktop GUI

We also provide a cross-platform desktop GUI:

<img alt="The GUI window" src="assets/GUI.png" width=850px>

The GUI contains four panels. The ```left panel``` contains the source code. It highlights different parts like keywords, parameters in `where` or `given` declarations, and numbers in different colors. The ```middle panel``` shows the output languages, using different color styles to highlight them. The ```right panel``` contains the rendered Latex pdf file. If there’s a bug in the Latex code causing a compile error, then the highlighted source code of Latex will be shown. 

The ```bottom panel``` shows important messages indicating whether the code compiles successfully or failed, along with error messages. The ```status bar``` also contains two parts: the left part shows compilation status and the right part shows the combined line number and column number.


### Unicode

Unicode characters should be first-class, and entering them isn't that difficult in most environments. We would like our IDE to make it easy, too.

Our [IDE](https://iheartla.github.io/iheartla/) supports many text replacements to facilitate writing Unicode characters.
You access them by typing `\` followed by the ASCII shortcut followed by a space. For example, `\sum ` becomes `∑`. See [Special Symbols](Keywords-And-Special-Symbols) for a full list.

On macOS, you can also set up system-wide substitutions (System Preferences > Keyboard > Text) for the characters you use often, such as \R for ℝ, \Z for ℤ, \times for ×, \in for ∈, \sum for ∑, \dot for ⋅, ^T for ᵀ, etc. There is a `Text Substitutions.plist` in the `extras/` folder that you can drag-and-drop into the substitutions panel in System Preferences.

Vim has digraphs: https://github.com/vim/vim/blob/master/runtime/doc/digraph.txt

Emacs has a TeX input mode, among other ways to enter Unicode characters: https://www.emacswiki.org/emacs/UnicodeEncoding

We would like to hear from Windows users how they manage automatic text replacement as well.