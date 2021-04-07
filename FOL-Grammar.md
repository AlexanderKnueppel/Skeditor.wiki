This wiki page is an overview of Skeditor's FOL Grammar.

### terms and formulas

terms may consist of variables (e.g. a, b, valueX), numbers (e.g. 1, -15, 987), scientific numbers (e.g. 1E-42), arithmetic operations (see below) and functions expecting n parameters.


formulas may consist of literals (e.g. a, !a), predicates (e.g. p(t), p()), quantifiers and logical operations (see below).

### order of operations
All arithmetic operators except for ^ are left-associative (i.e., a+b+c equlas (a+b)+c, whereas a^b^c equals a^(b^c)).
All logical operators except <- and <-> are right-associative.

## arithmetic operations
Basic mathmatical symbols.

simple

`<div style="background-color:#E8E8E8;color:#808080;  border-radius: 0.2em;">(a + b) - c</div>`

power
a^b

power of terms
(a + b)^((a*b)-c)

**Overview**
`<table style="width:100%">
  <tr>
    <th>Operation</th>
    <th>Syntax</th>
  </tr>
  <tr>
    <td>addition</td>
    <td>+</td>
  </tr>
  <tr>
    <td>substraction</td>
    <td>-</td>
  </tr>
  <tr>
    <td>multiplication</td>
    <td>*</td>
  </tr>
  <tr>
    <td>division</td>
    <td>/</td>
  </tr>
  <tr>
    <td>power</td>
    <td>^</td>
  </tr>
</table>`

## comparison operations
Operations to compare terms.

terms
(a + b) > c

a != 3

**Overview**
`<table style="width:100%">
  <tr>
    <th>Operation</th>
    <th>Syntax</th>
  </tr>
  <tr>
    <td>equals, not equals</td>
    <td>=, !=</td>
  </tr>
  <tr>
    <td>greater than, smaller than</td>
    <td>>, <</td>
  </tr>
  <tr>
    <td>greater or equals, smaller or equals</td>
    <td>>=, <=</td>
  </tr>
</table>`

## functions
In this Grammar, function calls without or with several parameters are allowed.
Note that the parameters are from type number. (?)
Return type from functiosn may be (?)

simple
f()

with multiple parameters being passed
someMethod(parameter1, parameter2)

Qualified identifiers are optional.
SomeClass.someMethod(someParameter)

When using known functions (see below) the parser checks if the number and format of passed parameter is correct. (?)

**Overview of known functions**
`<table style="width:100%">
  <tr>
    <th>Operation</th>
    <th>Syntax</th>
  </tr>
  <tr>
    <td>sinus, cosinus, tangens</td>
    <td>sin(x), cos(x), tan(x)</td>
  </tr>
  <tr>
    <td>maximum, minimum</td>
    <td>max(x, y), min(x,y)</td>
  </tr>
  <tr>
    <td>absolute value</td>
    <td>abs(x)</td>
  </tr>
</table>`


## quantifiers
The quantifiers for all and exists may contain a single or multiple members.

\forall (X) (x < y) 

\forall (x, y, z) (x + y < z)

Furthermore quantifiers may be contained in the domain of an other quantifier.

\forall (x) (\exists(y) (x > y))

**Overview**
`<table style="width:100%">
  <tr>
    <th>Operation</th>
    <th>Syntax</th>
  </tr>
  <tr>
    <td>For all</td>
    <td>\forall</td>
  </tr>
  <tr>
    <td>Exists</td>
    <td>\exists</td>
  </tr>
</table>`

## logical operations
Basic logical operations.

**Examples**
`<table style="width:100%">
  <tr>
    <th>Operation</th>
    <th>Syntax</th>
  </tr>
  <tr>
    <td>and</td>
    <td>&</td>
  </tr>
  <tr>
    <td>logical and</td>
    <td>&&</td>
  </tr>
  <tr>
    <td>or</td>
    <td>|</td>
  </tr>
  <tr>
    <td>logical or</td>
    <td>||</td>
  </tr>
  <tr>
    <td>implication</td>
    <td>-></td>
  </tr>
  <tr>
    <td>logical equivalence</td>
    <td>&lt;-&gt;</td> 
  </tr>
  <tr>
    <td>true, false</td>
    <td>\true, \false</td>
  </tr>
</table>`

### LL-Grammar
