# Overview

Gentzen's syntax is defined by the following context-free grammer:

```
<dict>     ::= {<premise>\n}+
<premise>  ::= <var>|<wff>
<var>      ::= <alpha>{<alnum>}*
<comment>  ::= # {{<alnum>}+}*
<wff>      ::= <var>|<unary>|<var>(<wff>)|(<wff>)<unary>|<wff><binary><wff>
<operator> ::= <binary>|<unary>
<binary>   ::= <and>|<or>|<imp>|<eq>
<unary>    ::= <not>
<not>      ::= !
<and>      ::= &&
<or>       ::= ||
<imp>      ::= ->
<eq>       ::= ==
<alnum>    ::= <alpha>|<digit>
<digit>    ::= 0|1|2|3|4|5|6|7|8|9
<alpha>    ::= <upper>|<lower>
<upper>    ::= A|B|C|D|E|F|G|H|I|J|K|L|M|N|O|P|Q|R|S|T|U|V|W|X|Y|Z
<lower>    ::= a|b|c|d|e|f|g|h|i|j|k|l|m|n|o|p|q|r|s|t|u|v|w|x|y|z
```

A dictionary is a file containing a set of premises.

Whitespace is ignored, except for newlines, with are used to delineate premises.

Comments begin with `#` and continue to the end of the line. There are no multi-line comments.

# Operators

Gentzen's operators are defined in the following table:

Operator    | Character
:-----------|---------:
NOT         |       `!`
AND         |      `&&`
OR          |      `||`
IMPLIES     |      `->`
EQUIVALENCE |      `==`

The table is sorted by operator precedence, though parentheses have trump all operators. Thus, `!A && B` translates to "Not A and B", while `!(A && B)` reads "Not A and not B".

# Variables

Variables begin with a letter, and may be followed by letters or digits.

**Examples of valid variable names**

```
a
A1
Apple
apple5
q84ljs
```

# Well-Formed Formulae

From the [Internet Encyclopedia of Philosophy](http://www.iep.utm.edu/prop-log):

>**Definition:** A well-formed formula (hereafter abbrevated as wff) of PL is defined >recursively as follows:
>
> 1. Any statement letter is a well-formed formula.
> 2. If α is a well-formed formula, then so is '¬α'.
> 3. If α and β are well-formed formulas, then so is '(α & β)'.
> 4. If α and β are well-formed formulas, then so is '(α v β)'.
> 5. If α and β are well-formed formulas, then so is '(α → β)'.
> 6. If α and β are well-formed formulas, then so is '(α ↔ β)'.
> 7. Nothing that cannot be constructed by successive steps of (1)-(6) is a well-formed formula.

In other words, a WFF is a statement, a negated statement, a negated WFF, or two WFFs joined by a binary operator.

**A note about negation**

Because negation is the highest-precedence operator, a WFF must be wrapped in parentheses to be negated. However, a variable does not need to be wrapped in parentheses to be negated. For example:

```
!A
!(A -> B)
```
