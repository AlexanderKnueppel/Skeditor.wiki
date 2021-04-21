This wiki page is an overview of Skeditor's FOL Grammar rules.

### terms and formulas

terms may consist of variables (e.g. a, b, valueX), numbers (e.g. 1, -15, 987), scientific numbers (e.g. 1E-42), arithmetic operations (see below) and functions expecting none or several parameters.

formulas may consist of predicates (e.g. #p(t), #p()), quantifiers and logical operations (see below). **TODO**

### order of operations
All arithmetic operators except for ^ are left-associative (i.e., a+b+c equlas (a+b)+c, whereas a^b^c equals a^(b^c)).
All logical operators except <- and <-> are right-associative.

## arithmetic operations
Basic mathmatical symbols can be used similar to other common grammars.

simple term<br>
`(a + b) - c`

power example<br>
`a^b`

power of terms<br>
`(a + b)^((a*b)-c)`

**Overview**
<table style="width:100%">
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
</table>

## comparison operations
Operations to compare single variables or numbers/scientific numbers and terms may look like the following example.

term comparison<br>
`(a + b) > (c * 3)`

single value comparison<br>
`a != 3`

**Overview**
<table style="width:100%">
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
</table>

## functions
In this grammar, function calls without or with several parameters are allowed.
Note that function parameters and return type are numbers.

simple function<br>
`f()`

with multiple parameters being passed<br>
`someMethod(parameter1, parameter2)`

qualified identifiers are allowed<br>
`SomeClass.someMethod(someParameter)`

Some common mathematical functions are already specified in the grammar. 
Known functions have the prefix `\` to be recognized and checked on number of parameters. 
The following table shows the currently known functions.

**Overview of known functions**
<table style="width:100%">
  <tr>
    <th>Operation</th>
    <th>Syntax</th>
  </tr>
  <tr>
    <td>sinus, cosinus, tangens</td>
    <td>\sin(x), \cos(x), \tan(x)</td>
  </tr>
  <tr>
    <td>maximum, minimum</td>
    <td>\max(x, y), \min(x,y)</td>
  </tr>
  <tr>
    <td>absolute value</td>
    <td>\abs(x)</td>
  </tr>
</table>

## quantifiers
The quantifiers _for all_ and _exists_ may contain a single or multiple members.

simple example for quantifiers<br>
`\forall (X) (x < y)`

example with more than one variable<br>
`\forall (x, y, z) (x + y < z)`

quantifiers may be contained in the domain of an other quantifier<br>
`\forall (x) (\exists(y) (x > y))`

**Overview**
<table style="width:100%">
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
</table>

## logical operations
This grammar provides basic logical operations to build formulas like<br>
`(a ∧ b ∧ c) → ¬(a ∨ b)`

with the following syntax<br>
`(#a() & #b() & #c()) -> !(#a() | #b())`

**Examples**
<table style="width:100%">
  <tr>
    <th>Operation</th>
    <th>Syntax</th>
  </tr>
  <tr>
    <td>and, logical and</td>
    <td>&, &&</td>
  </tr>
  <tr>
    <td>or, logical or</td>
    <td>|, ||</td>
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
</table>