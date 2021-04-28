We'll show many grammar rules, please refer the source code for more details.

# The skeleton of a valid input

The input file consists of three parts: ```directives```, ```statement block``` and ```parameter block```. ```directives``` is optional, it has to be at the beginning of the code if used. ```Parameter block``` is also optional and it defines the parameters and their types, it supports an optional keyword ```where``` or ```given``` in front of parameter definitions. ```Statement block``` is required in the code. ```Statement block``` and ```parameter block``` are ```interleaved```. Let's first see an easy example as follows.

```
from trigonometry: sin

b = sin(a)

where
a: scalar: angle 
```
The first line is a ```directive```, it imports function ```sin``` from the builtin package ```trigonometry```. More details for directives are in [Builtin Functions](Builtin-Functions) page.

The code has one scalar parameter ```a```. There's only one statement here and ```b``` is the return value for this function. I❤️LA will output a function whose return value is a ```structure``` for C++ or a ```class``` for Numpy which includes all the symbols on the left hand side of each assignment.

We use ```line``` or ```semicolon``` as separator between different parts. For all the parts, only statement is required, the other three are ```optional```. 

The following example shows the interleaved ```statement block``` and ```parameter block```.

```
from trigonometry: sin

b = sin(a)

where
a: scalar: angle 
```

# Single character identifiers

I❤️LA is very terse. By default, we use single character as identifier, the user can also use multi-character identifiers or characters wrapped by backticks. More details are in [Identifiers](Identifier) page. 

In addition to ```⋅```, ```Juxtaposition``` and ```space``` also represent multiplication in I❤️LA. This is very convenient for users to write the statement, on the other side, the language has to deal with ```space``` elsewhere, thus the user will see lots of ```{hspace}``` in our grammar.

# Definition for parameters
All parameters are defined inside the ```where``` block, here is the grammar.
```
where_condition = identifier {hspace} ':' {hspace} la_type { {hspace} ':' {hspace} description};
```
```identifier``` is the name of the parameter, ```la_type``` specifies the data type, ```description``` is a string that user can show the usage of the parameter.