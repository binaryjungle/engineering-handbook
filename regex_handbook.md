# Regex Handbook

<table>
<tr>
<td align="center"><a href="#literals"><b> Literals </b></a></td>
<td align="center"><a href="#character-sets"><b> Character Sets </b></a></td>
<td align="center"><a href="#repetitions"><b> Repetitions </b></a></td>
</tr>
<tr>
<td align="center"><a href="#grouping"><b> Grouping </b></a></td>
<td align="center"><a href="#anchors"><b> Anchors </b></a></td>
<td align="center"><a href="#assertions"><b> Assertions </b></a></td>
</tr>
</table>


## Literals:
<a href="#regex-handbook"><b> Top </b></a>

Very basic FIND using a literal character.

```bash
/apple/
```
***Example:***

> this is **apple**.

#### Wildcard and Metacharacters:

- A . [DOT] is a wildcard.
- DOT will match any single character.
- DOT will not match newline (\n).
- \r, \n, \t, \v, \f are metacharacters.

```
/.e./
/a\tb/
```

__Example:__

> this is **beg**, __fed__, **pen**.   
> gap between **a    b** is called a tab.

<a id="character-sets"></a>
## Character-Sets:
<a href="#regex-handbook"><b> Top </b></a>

- Only ONE character will be FOUND.   
- In below example, either c or f will be FOUND.   
- SQUARE BRACKETS are used for character sets.   
- All characters are literals but 3 characters (\, -, ]) alone needs ESCAPING.

```bash
/[cf]an/
```
__Example:__

> this is **can** or **fan**.

#### Negation:

- FIND all except the negated characters.   
- ^ is used to denote negation.   

```bash
/[^t]oy/
```
__Example:__

> **boy** likes toy.

#### Character Ranges:

- FIND single character using ranges than typing multiple literals.
- A range can be provided using hyphenated (-) format, shorthand format or POSIX format.

0-9  
a-z   
A-Z   
\d (digits)   
\w (digits, alphabets and underscore)   
\s (spaces, tabs, newline, carriage return)   
\D (NOT digits. SAME as ^\d or ^0-9)   
\W (NOT digits, alphabets and underscore)   
\S (NOT spaces, tabs, newline, carriage return)   
[:digit:]   
[:alpha:]   
[:alnum:]   

```
/bill_[0-9]/
/bill_[0-9][0-9]/
```
__Example:__

> this is **bill_1**.   
> this is **bill_76**. 

<a id="repetitions"></a>
## Repetitions:
<a href="#regex-handbook"><b> Top </b></a>

#### Greedy (reaches till last possible match in the string/line):   

FIND same characters being repeated as far as possible in the string or line.

```
/cars*/ - 0 or more
/.*,/
```
__Example:__

> this is **car**.   
> this is **cars**.   
> **mercury, venus, earth, mars, jupiter, saturn,** uranus and neptune are planets.

```
/yes+/ - 1 or more
/.+,/
```
__Example:__

> this is **yes**.   
> this is **yesssss**.   
> **mercury, venus, earth, mars, jupiter, saturn,** uranus and neptune are planets.

```
/fruits?/ - 0 or 1
/ab?/
```
__Example:__

> this is **fruit**.   
> this is **fruits**.   
> **ab** are the first 2 alphabets.

#### Lazy (stops at first match in the string/line):   

- FIND same characters being repeated and stop after FIRST match.
- ? will be used after repetition characters *, + and ?

```
/cars*/ - 0 or more
/.*?,/
```
__Example:__

> this is **car**.   
> this is **cars**.   
> **mercury, ** __venus, __ **earth, ** __mars, __ **jupiter, **__saturn, __uranus and neptune are planets.

```
/yes+/ - 1 or more
/.+?,/
```
__Example:__

> this is **yes**.   
> this is **yesssss**.   
> **mercury, ** __venus, __ **earth, ** __mars, __ **jupiter, **__saturn, __uranus and neptune are planets.

```
/fruits?/ - 0 or 1
/ab??/
```
__Example:__

> this is **fruit**.   
> this is **fruits**.   
> **a** is the first **a**lph**a**bet.

#### Quantified Repetitions:

- FIND only if certain number of times (count) repetitions occurred.
- {min, max} is used to mention repetition count.
- {9} - min and max have same values.
- {9,} - min provided but maximum is infinity.
- {3, 5} - minimum to maximum repetion counts are provided.

```
/\d{15,16}/
```
__Example:__

> visa (**1234567890123456**) and amex (**123456789012345**) are credeit card providers.

## Grouping:
<a href="#regex-handbook"><b> Top </b></a>

- FIND the grouped words/expressions and captures them.
- FOUND captures can also be used in further expressions.
- Alternation can be done using pipe (|).
- Can be used for backreference during substitution.
- Repetitions can be applied on the group.
- ?: do not captures groups

```
/(plants)/
/(plants|trees)/
/<(b|i|em)>(.+)</\1>/
/^(.+), (.+)$/
/(\d\d\d\d){4}/
/(?:lion)/

```
__Example:__.   

> **plants** grow from seeds.   
> **trees** also grow from seeds.   
> **<i>italics</i>** is a HTML tag.   
> Ram, Mohan can be replaced with Mohan Ram using $2 $1.   
> **1234567890123456** is a credit card.
> lion lives in forest. **$1 eats** meat do not do anything

## Anchors:
<a href="#regex-handbook"><b> Top </b></a>

- ^ beginning of string.
- $ end of string.
- /A beginning of string/data. never end of line breaks. used with multiline mode.
- /Z end of string/data. never end of line breaks. used with multiline mode.
- word means a-zA-Z0-9_. All other characters are boundaries.
- \b detects word boundary
- \B ignore word boundary

```
/^(men)/
/(men)$/
/\Afarm$^land\Z/
/\bland\b/
/\Bland\b/
```
__Example:__   

> **men** will be men.   
> men will be **men**.   
> **farm   
> land**   
> this is farm **land**.   
> nether**land** is called dutch.   

## Assertions:
<a href="#regex-handbook"><b> Top </b></a>

- ?= Lookahead for true condition.
- ?! Lookahead for false condition.
- ?<= Lookback for true condition.
- ?<! Lookback for false condition.

#### Lookahead True

```
\w+(?= pradesh) - lookahead placed right
(?=\w+ pradesh)\w+ - lookahead placed left
```

__Example:__   

> **andhra** pradesh, **madhya** pradesh and **arunachal** pradesh are indian states.

#### Lookahead False

```
/\w+(?! pradesh) - lookahead placed right
(?!\w+ pradesh)\w+ - lookahead placed left
```

__Example:__   

> andhra **pradesh**, madhya **pradesh** **and** arunachal **pradesh** **are** **indian** **states**.   

#### Lookback True

```
/(?<=Mrs? )\b\w+\b/
```

__Example:__   

> Mr **Ram**, Mr **Babu**, Mrs **Selvi**, Ms Malar and Mrs **Madhu** are siblings.   

#### Lookback False

```
/(?<!, )\b\w+\b/
```

__Example:__   

> **Kumar**, Ram; **Seth**, Raghu; **Babu**, Nirmal;   

#### Assertion Examples

Find duplicated word in single line:

```
(\b\w+\b)(?=.*\1)
```

__Example:__   

> Ram was born January and joined this company on February.   
> Raghu was born **January** and joined this company on January.   

Finding enclosed data:

```
(?<=\<).+(?=\>)
(?<=\<|"|').+(?=\>|"|')
```

__Example:__   

> Ram Kumar <**ram.kumar@nowhere.com**>   
> Raghu Seth <**raghu.seth@nowhere.com**>   
> Nirmal Babu <**nirmal.babu@nowhere.com**>   
> Ram Kumar <**ram.kumar@nowhere.com**>   
> Raghu Seth "**raghu.seth@nowhere.com**"   
> Nirmal Babu '**nirmal.babu@nowhere.com**'   

Numbers in Dates:

```
(?=\d{4}-\d{2}-\d{2})\d{4}
```

__Example:__   

> **2000**-01-01   

Password Validation:

```
(?=.*[a-z])(?=.*[A-Z])(?=.*[0-9])(?=.*[|~!@]).{8,}
```

__Example:__   

> **Re@dy2go**   

Finding Commented Lines:

```
/^(?!\s*#).*$/
```

__Example:__   

> \#performing addition   
> **a=b+c**   
> \#performing subtraction   
> **a=b-c**   
