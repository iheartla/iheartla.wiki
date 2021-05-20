# I❤️LA: Compilable Markdown for Math

I❤️LA is a compilable markdown for math. It can generate working code in your favorite language (C++, Python, more to come) and LaTeX for expressions such as this:

```
∑_i a_i b_i
where
a: ℝ^n
b: ℝ^n
```

or this:

```
A_ij = { 1 if (i,j) ∈ E
         0 otherwise
where
A: ℝ^(n × n)
E: { ℤ × ℤ }
n: ℤ
```

or this:

```
[ t^3 t^2 t 1 ] [ -1  3 -3  1
                   3 -6  3  0
                  -3  3  0  0
                   1  0  0  0 ] P
where
t: ℝ
P: ℝ^(4 × d)
```

If you encounter any bugs, please create an issue!

## How to use I❤️LA
There are three ways to use I❤️LA: on the command line, a desktop GUI, or entirely in a [web browser](https://iheartla.github.io/iheartla/). You can see many examples [here](https://iheartla.github.io/).

### The command line
The -h and –help parameters provide full usage information:
```
$ python3 app.py -h
usage: app.py [-h] [-o {numpy,eigen,latex,matlab}] [--GUI] [input [input ...]]

I Heart LA

positional arguments:
  input                 The I Heart LA files to compile.

optional arguments:
  -h, --help            show this help message and exit
  -o {numpy,eigen,latex,matlab}, --output {numpy,eigen,latex,matlab}
                        The output language
  --GUI                 Launch the GUI editor
```

The GUI will show up as long as ```--GUI``` option exists. In this case, if there's an input file, the GUI will load the file and compile the content automatically. In command line, You can use ```-o``` option to specify output language like ```-o numpy```, ```-o eigen```, ```-o latex```, and ```-o matlab```. You can output more than one language using ```,``` as separator, for example, ```-o numpy,eigen``` will generate both Numpy and Eigen code. If you don't use ```-o``` option, it will generate all three output languages by default.

### The GUI

In order to make our tool easy for developers to use, we also provide a user friendly GUI. We provide several menus: ```File``` enables developers to open and save the source code and the output language code. ```Edit``` supports common operations like copy, paste, cut, redo and undo. ```Run``` supports compiling. ```Languages``` is used to switch between output languages like C++ and Python.

<img alt="The GUI window" src="assets/GUI.png" width=850px>

The GUI contains four panels. The ```left panel``` contains the source code. It highlights different parts like keywords, parameters in where or given declarations, and numbers in different colors. The ```middle panel``` shows the output languages, it uses different colors style to highlight them. The ```right panel``` contains the rendered Latex pdf file. If there’s a bug in the Latex code causing compile error, then the highlighted source code of Latex will show up. 

The ```bottom panel``` shows important messages indicating whether the code compiles successfully or failed with some reasons. The ```status bar``` also contains two parts: the left part shows the compiling status and the right part shows the combined line number and column number.


### Unicode

Unicode characters should be first-class, and entering them isn't that difficult in most environments these days. We would like our GUI to make it easy, too.

On macOS, you can set up system-wide substitutions (System Preferences > Keyboard > Text) for the characters you use a lot, such as \R for ℝ, \Z for ℤ, \times for ×, \in for ∈, \sum for ∑, \dot for ⋅, ^T for ᵀ, etc. There is a `Text Substitutions.plist` in the `extras/` folder that you can drag-and-drop into the substitutions panel in System Preferences.

Vim has digraphs: https://github.com/vim/vim/blob/master/runtime/doc/digraph.txt

Emacs has a TeX input mode, among other ways to enter Unicode characters: https://www.emacswiki.org/emacs/UnicodeEncoding

We would like to hear from Windows users.

Our GUI editor's substitutions are a work in progress. The current list is:
{'R': 'ℝ', 'Z': 'ℤ', 'x': '×', 'times': '×', 'inf': '∞', 'in': '∈', 'sum': '∑',
'had': '∘', 'kro': '⊗', 'dot': '⋅', 'T': 'ᵀ', '^T': 'ᵀ', 'par': '∂', 'emp': '∅',
'arr': '→', 'int': '∫', 'dbl': '‖', 'pi': 'π', 'sig': 'σ', 'rho': 'ρ',
'phi': 'ϕ', 'theta': 'θ', 'alpha': 'α', 'beta': 'β',  'gamma': 'γ',
'u0': '₀', 'u1': '₁', 'u2': '₂', 'u3': '₃', 'u4': '₄', 'u5': '₅', 'u6': '₆', 'u7': '₇', 'u8': '₈', 'u9': '₉',
'_0': '₀', '_1': '₁', '_2': '₂', '_3': '₃', '_4': '₄', '_5': '₅', '_6': '₆', '_7': '₇', '_8': '₈', '_9': '₉',
's0': '⁰', 's1': '¹', 's2': '²', 's3': '³', 's4': '⁴', 's5': '⁵', 's6': '⁶', 's7': '⁷', 's8': '⁸', 's9': '⁹', 's-1': '⁻¹', '^-1': '⁻¹',
'^0': '⁰', '^1': '¹', '^2': '²', '^3': '³', '^4': '⁴', '^5': '⁵', '^6': '⁶', '^7': '⁷', '^8': '⁸', '^9': '⁹',
'_a': 'ₐ', '_e': 'ₑ', '_h': 'ₕ', '_i': 'ᵢ', '_j': 'ⱼ', '_k': 'ₖ',
'_l': 'ₗ', '_m': 'ₘ', '_n': 'ₙ', '_o': 'ₒ', '_p': 'ₚ', '_s': 'ₛ', '_t': 'ₜ', '_u': 'ᵤ',
'_v': 'ᵥ', '_x': 'ₓ', '1': '𝟙', 'cdot': '⋅', 'nabla': '∇',
'sqrt': '√', '+-': '±', '<=': '≤', '<=>': '⇔', '>=': '≥', '1/2': '½',
'1/3': '⅓', '1/4': '¼', '1/5': '⅕', '1/6': '⅙', '1/8': '⅛', '2/3': '⅔', '2/5': '⅖',
'3/4': '¾', '3/5': '⅗', '3/8': '⅜', '4/5': '⅘', '5/6': '⅚', '5/8': '⅝', '7/8': '⅞',
'heart': '❤️', 'iheartla': 'I❤️LA',
'le':'≤', 'ge':'≥', 'ne': '≠', 'notin':'∉', 'div':'÷', 'nplus': '±',
'linner': '⟨', 'rinner':'⟩', 'num1': '𝟙',
'hat': circumflex on the character to the left, 'bar': overbar on the character to the left}

You access them by typing `\sum ` (note the trailing space) for ∑.