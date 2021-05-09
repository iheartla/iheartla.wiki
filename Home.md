# I❤️LA: Compilable Markdown for Math

I❤️LA is a compilable markdown for math. It can generate working code in your favorite language (C++, Python, more to come) and LaTeX. Try entering a simple expression to get started:

```
5+7
```

Unlike directly compiled or interpreted languages which might return `12`, I❤️LA returns a compilable function in the target language for this expression. For example, the MATLAB output is a function (by default called `iheartla`) which computes the input expression and returns the result:

```matlab
function iheartlaResultType = iheartla()
% iheartlaResultType = iheartla()
%
%    5+7
%    
    ret = 5 + 7;
    iheartlaResultType.ret = ret;
end
```

Linear algebra is all about [matrices](https://en.wikipedia.org/wiki/Matrix_(mathematics)). In I❤️LA, matrices can be written out as two-dimensional arrays of numbers, just as they would on the chalkboard:

```
[    8     1     6
     3     5     7
     4     9     2]
```

Targeting C++ with [Eigen](https://eigen.tuxfamily.org/), the output `iheartla` function will be:

```cpp
iheartlaResultType iheartla()
{
    Eigen::Matrix<double, 3, 3> ret_0;
    ret_0 << 8, 1, 6,
    3, 5, 7,
    4, 9, 2;
    Eigen::Matrix<double, 3, 3> ret = ret_0;
    return iheartlaResultType(ret);
}
```

## More quickstart


```
∑_i a_i b_i
where
a_i: ℝ
b_i: ℝ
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

## How to get I❤️LA
Download a [release](https://github.com/pressureless/linear_algebra/releases) or following the [installation instructions](Installation).

## How to use I❤️LA
There are three ways to use I❤️LA: the command line, the GUI and the [web browser](https://cragl.cs.gmu.edu/iheartla/browser/). You can see several demos [here](https://cragl.cs.gmu.edu/iheartla/evaluation/gallery/)

### The command line
The -h and –help parameters provide full usage information:
```
$ python3 app.py -h
usage: app.py [-h] [-o {numpy,eigen,latex}] [--GUI] [input [input ...]]

I Heart LA

positional arguments:
  input                 The I Heart LA files to compile.

optional arguments:
  -h, --help            show this help message and exit
  -o {numpy,eigen,latex}, --output {numpy,eigen,latex}
                        The output language
  --GUI                 Launch the GUI editor
```

The GUI will show up as long as ```--GUI``` option exists. In this case, if there's an input file, the GUI will load the file and compile the content automatically. In command line, You can use ```-o``` option to specify output language like ```-o numpy```, ```-o eigen``` and ```-o latex```. You can output more than one language using ```,``` as separator, for example, ```-o numpy,eigen``` will generate both Numpy and Eigen code. If you don't use ```-o``` option, it will generate all three output languages by default.

### The GUI

In order to make our tool easy for developers to use, we also provide a user friendly GUI. We provide several menus: ```File``` enables developers to open and save the source code and the output language code. ```Edit``` supports common operations like copy, paste, cut, redo and undo. ```Run``` supports compiling. ```Languages``` is used to switch between output languages like C++ and Python.

<img alt="The GUI window" src="assets/GUI.png" width=850px>

The GUI contains four panels. The ```left panel``` contains the source code. It highlights different parts like the keywords, the parameters in the where block, the numbers with different colors. The ```middle panel``` shows the output languages, it uses different colors style to highlight them. The ```right panel``` contains the rendered Latex pdf file. If there’s a bug in the Latex code causing compile error, then the highlighted source code of Latex will show up. 

The ```bottom panel``` shows important messages indicating whether the code compiles successfully or failed with some reasons. The ```status bar``` also contains two parts: the left part shows the compiling status and the right part shows the combined line number and column number.


### Unicode

Unicode characters should be first-class, and entering them isn't that difficult in most environments these days. We would like our GUI to make it easy, too.

On macOS, you can set up system-wide substitutions (System Preferences > Keyboard > Text) for the characters you use a lot, such as \R for ℝ, \Z for ℤ, \times for ×, \in for ∈, \sum for ∑, \dot for ⋅, ^T for ᵀ, etc.

Vim has digraphs: https://github.com/vim/vim/blob/master/runtime/doc/digraph.txt

Emacs has a TeX input mode, among other ways to enter Unicode characters: https://www.emacswiki.org/emacs/UnicodeEncoding

We would like to hear from Windows users.

Our GUI editor's substitutions are a work in progress. The current list is:
{'R': 'ℝ', 'Z': 'ℤ', 'x': '×', 'times': '×', 'inf': '∞', 'in': '∈', 'sum': '∑',
'had': '∘', 'kro': '⊗', 'dot': '⋅', 'T': 'ᵀ', 'par': '∂', 'emp': '∅',
'arr': '→', 'int': '∫', 'dbl': '‖', 'pi': 'π', 'sig': 'σ', 'rho': 'ρ',
'phi': 'ϕ', 'the': 'θ'}

In the latest release, you access them by typing \sum\ for ∑. In the next release (or if you run from source), you type \sum as in TeX (no more trailing \).
