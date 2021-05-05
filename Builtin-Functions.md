# Quickstart
The following example shows how to call the two builtin functions: ```exp``` which can be called directly and ```sin``` which must be imported.
```
from trigonometry: sin

c = sin(a) + exp(b)

where

a ∈ ℝ
b ∈ ℝ
```
# Grammar
There're many common functions in Linear algebra. In order to make them easy for users to call in different languages, we provide some of them as builtin functions. 

We categorize them into two types: functions that can be called ```directly``` or functions that require an ```import directive```.

## Functions that can be called directly

Some functions are too common that there's no need to put them into a separate package. Here is the list of them.
```
exp_func = 'exp' '(' {hspace} expression {hspace} ')'
log_func = 'log' '(' {hspace} expression {hspace} ')'
ln_func = 'ln' '(' {hspace} expression {hspace} ')'
sqrt_func = 'sqrt' '(' {hspace} expression {hspace} ')'
```
The parameter for all the four functions can only be ```scalar value```.

## Functions that need an import directive

For now, we only support two libraries: ```trigonometry``` and ```linearalgebra```. Here is the list of functions in ```trigonometry```:
```sin```, ```asin```, ```cos```, ```acos```, ```tan```, ```atan```, ```atan2```, ```sinh```, ```asinh```, ```cosh```, ```acosh```, ```tanh```, ```atanh```, ```cot```, ```sec```, ```csc```. Here is the list of functions in ```linearalgebra ```: ```trace``` or ```tr```, ```diag```, ```vec```, ```det```, ```rank``` and ```inv```.

In order to use them, we need to import them at the beginning of the input file.
```
import = 'from' {hspace}+ package {hspace} ':' {hspace} names {{hspace} ',' {hspace} names};
```
If we want to use sin function from the trigonometry library, then we can write as follows
```
from trigonometry: sin
```

The grammar for those functions is very similar, here we only list two representatives.
```
sin_func = 'sin' {('^' integer) | unicode_integer} '(' {hspace} expression {hspace} ')';
atan2_func = 'atan2' '(' {hspace} expression {hspace} params_separator {hspace} expression {hspace} ')';
```
Atan2 function requires two parameters while other functions all require one parameter as sin function.

In addition to the normal function definition, we also provide a power parameter for those functions. Here ```sin^2(2)``` is the same as ```sin(2)^2```. 

We make the type of parameter be flexible. If the function is called without a power, then the parameter can be ```scalar```, ```vector``` and ```matrix```. Otherwise, the parameter must be ```scalar``` type. 



