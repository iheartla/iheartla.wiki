You'll see many grammar rules, please refer the source code for more details.

# The skeleton of a valid input

The input file consists of three parts: ```directives```, ```statement block``` and ```parameter block```. ```directives``` is optional, it has to be at the beginning of the code if used. ```Parameter block``` is also optional and it defines the parameters and their types, it supports an optional keyword ```where``` or ```given``` in front of parameter definitions. ```Statement block``` must exist in a valid input. ```Statement block``` and ```parameter block``` are ```interleaved```. Let's first see an easy example as follows.

```
from trigonometry: sin

b = sin(a)

where
a: scalar: angle 
```
The first line is a ```directive```, it imports function ```sin``` from the builtin package ```trigonometry```. More details for directives are in [Builtin Functions](Builtin-Functions) page.

The code has one scalar parameter ```a```. There's only one statement here and ```b``` is a new variable. I❤️LA will output a function which returns a ```struct``` for C++ or a ```class``` for Numpy that includes all the symbols on the left hand side of each assignment.

I❤️LA uses ```line``` or ```semicolon``` as separator between different parts. 

The following example shows the interleaved ```statement block``` and ```parameter block```.

```
from trigonometry: sin, cos

given 
a: scalar

b = sin(a)
d = cos(a) + b

where
c: scalar 

f = cos(c)
e: scalar 
```
There are three parameter blocks and the last one (```e```) uses neither keyword ```given``` or ```where```. There are two statement blocks, the first one has two assignments (```b``` and ```d```) and the second one defines ```f``` only.

To see the output of I❤️LA, please refer to [Builtin Functions](Builtin-Functions) page.
# Single character identifiers

I❤️LA is very terse. By default, it uses single character as identifier, users can also use multi-character identifiers or characters wrapped by backticks. More details are in [Identifiers](Identifier) page. 

In addition to ```⋅```, ```Juxtaposition``` and ```space``` also represent multiplication in I❤️LA. This is very convenient for users to write the statement while the language has to deal with ```space``` carefully, users will see lots of ```{hspace}``` in the grammar.

# Definition for parameters
All parameters are defined inside the ```parameter block```, here is the grammar.
```
where_condition = identifier {hspace} ':' {hspace} la_type { {hspace} ':' {hspace} description};
```
```identifier``` is the name of the parameter, ```la_type``` specifies the data type, ```description``` is a comment string that users can show the usage of the parameter.