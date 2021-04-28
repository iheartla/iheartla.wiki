We'll show many grammar rules, please refer the source code for more details.

# The skeleton of a valid input

The input file consists of four parts: ```directives```, ```statement```, the keyword ```where/given``` and ```parameters```. We take the following example to show the usage.
```
from trigonometry: sin

B = sin(a)

where

a: scalar: angle 
```
The code has one scalar parameter ```a```, it imports function ```sin``` from the builtin package ```trigonometry```. There's only one statement here and ```B``` is the return value for this function.

We use ```line``` or ```semicolon``` as separator between different parts. For all the parts, only statement is required, the other three are ```optional```. 

Directives are always at the beginning of the source code. If we're going to import functions from libraries, we have to add associated directives. More details for directives are in [Builtin Functions](Builtin-Functions) page.

# Single character identifiers

I❤️LA is very terse. By default, we use single character as identifier, the user can also use multi-character identifiers or characters wrapped by backticks. More details are in [Identifiers](Identifier) page. 

In addition to ```⋅```, ```Juxtaposition``` and ```space``` also represent multiplication in I❤️LA. This is very convenient for users to write the statement, on the other side, the language has to deal with ```space``` elsewhere, thus the user will see lots of ```{hspace}``` in our grammar.

# Definition for parameters
All parameters are defined inside the ```where``` block, here is the grammar.
```
where_condition = identifier {hspace} ':' {hspace} la_type { {hspace} ':' {hspace} description};
```
```identifier``` is the name of the parameter, ```la_type``` specifies the data type, ```description``` is a string that user can show the usage of the parameter.