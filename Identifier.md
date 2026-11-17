I❤️LA encourages the use of single-letter identifiers. For example:

```
a = 1
b = ( 3,-4 )
A = [ 2 0
      0 2 ]
γ = 2a + c
β = AQᵀb

where

c ∈ ℝ
Q ∈ ℝ^(2×2)
```

Unicode marks are supported, so you can also write:

```
ū = (0,1)
```

Identifiers can also appear with [subscripts](Identifiers-with-Subscripts) to access
elements of a matrix, vector, or sequence.

# Edge cases

If you really want to use multi-character identifiers, you can:

```
abc = 2
ab = 3
c = 4
d = abc
```

Since juxtaposition is multiplication, the value of `d` is not clear to a reader. This is why I❤️LA discourages multi-character identifier names. (Technically, I❤️LA resolves such expressions by greedily matching longer identifiers from left to right, so `d` is `2` in the above example.) To make the value of `d` clear to a reader, you can add spaces or parentheses as in `d = ab c` or `d = ab(c)`.

A name may begin with a word keyword (`sumd`, `expd` are names). Symbol keywords (`π`, `ℝ`, `ℤ`, `∑`, `⊂`, `∈`, `#`, `Δ`, `∇`, `𝕕`) never begin a name, so `πd` is `π` times `d`.

Finally, if you want your identifier to use very special characters like underscore `_` which means subscript and caret `^` which means superscript, wrap the identifier in backticks, as in ```` `wow_this^is^a^strange;identifier` = 100````.

A backtick name of the form `` `$…$` `` holds LaTeX, which the LaTeX and MathJax outputs typeset verbatim: `` `$\boldsymbol{u}_ε$`(r) = … ``. [H❤️rtDown](https://github.com/iheartla/heartdown) papers use this for symbols such as `` `$E_\text{data}$` ``.

# Grammar

```
identifier_alone::IdentifierAlone
    = !KEYWORDS( value:/[A-Za-z\p{Ll}\p{Lu}\p{Lo}]\p{M}*/ | '`' id:/[^`]*/ '`')
    | value:(PREFIX_KEYWORD /[A-Za-z\p{Ll}\p{Lu}\p{Lo}]\p{M}*/)
```

Single-character identifiers are defined as an:
 - uppercase or lowercase ASCII letter
 - [lowercase](https://www.compart.com/en/unicode/category/Ll),
[uppercase](https://www.compart.com/en/unicode/category/Lu),
or ["other"](https://www.compart.com/en/unicode/category/Lo)
Unicode letter.

A single character can also be decorated with zero or more Unicode [marks](https://www.regular-expressions.info/unicode.html).

Alternatively, if you wrap an identifier in backticks, the identifier can include any symbol except a backtick itself.

In generated code, a backtick name becomes a valid identifier in the target language: brackets and braces are dropped, and a minus in a subscript becomes `m`. So `` `b_{-1}` `` is `b_m1` and `` `D_{-k}` `` is `D_mk`, distinct from `` `b_1` `` (`b_1`) and `` `D_k` `` (`D_k`).
