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

<ins>*Code:*</ins>

```bash
/apple/
```
<ins>*Output:*</ins>

> this is **apple**.

#### Wildcard and Metacharacters:

- A . [DOT] is a wildcard.
- DOT will match any single character.
- DOT will not match newline (\n).
- \r, \n, \t, \v, \f are metacharacters.

<ins>*Code:*</ins>

```
/.e./
/a\tb/
```

<ins>*Output:*</ins>

> this is **beg**, __fed__, **pen**.   
> gap between **a    b** is called a tab.

<a id="character-sets"></a>
## Character-Sets:
<a href="#regex-handbook"><b> Top </b></a>

- Only ONE character will be FOUND.   
- In below example, either c or f will be FOUND.   
- SQUARE BRACKETS are used for character sets.   
- All characters are literals but 3 characters (\, -, ]) alone needs ESCAPING.

<ins>*Code:*</ins>

```
/[cf]an/
```
<ins>*Output:*</ins>

> this is **can** or **fan**.

#### Negation:

- FIND all except the negated characters.   
- ^ is used to denote negation.   

<ins>*Code:*</ins>

```bash
/[^t]oy/
```
<ins>*Output:*</ins>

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

<ins>*Code:*</ins>

```
/bill_[0-9]/
/bill_[0-9][0-9]/
```
<ins>*Output:*</ins>

> this is **bill_1**.   
> this is **bill_76**. 

<a id="repetitions"></a>
## Repetitions:
<a href="#regex-handbook"><b> Top </b></a>

#### Greedy (reaches till last possible match in the string/line):   

FIND same characters being repeated as far as possible in the string or line.

<ins>*Code:*</ins>

```
/cars*/ - 0 or more
/.*,/
```
<ins>*Output:*</ins>

> this is **car**.   
> this is **cars**.   
> **mercury, venus, earth, mars, jupiter, saturn,** uranus and neptune are planets.

<ins>*Code:*</ins>

```
/yes+/ - 1 or more
/.+,/
```
<ins>*Output:*</ins>

> this is **yes**.   
> this is **yesssss**.   
> **mercury, venus, earth, mars, jupiter, saturn,** uranus and neptune are planets.

<ins>*Code:*</ins>

```
/fruits?/ - 0 or 1
/ab?/
```
<ins>*Output:*</ins>

> this is **fruit**.   
> this is **fruits**.   
> **ab** are the first 2 alphabets.

#### Lazy (stops at first match in the string/line):   

- FIND same characters being repeated and stop after FIRST match.
- ? will be used after repetition characters *, + and ?

<ins>*Code:*</ins>

```
/cars*/ - 0 or more
/.*?,/
```
<ins>*Output:*</ins>

> this is **car**.   
> this is **cars**.   
> **mercury,** *venus,* **earth,** *mars,* **jupiter,** *saturn,* uranus and neptune are planets.

<ins>*Code:*</ins>

```
/yes+/ - 1 or more
/.+?,/
```
<ins>*Output:*</ins>

> this is **yes**.   
> this is **yesssss**.   
> **mercury,** *venus,* **earth,** *mars,* **jupiter,** *saturn,* uranus and neptune are planets.

<ins>*Code:*</ins>

```
/fruits?/ - 0 or 1
/ab??/
```
<ins>*Output:*</ins>

> this is **fruit**.   
> this is **fruits**.   
> **a** is the first **a**lph**a**bet.

#### Quantified Repetitions:

- FIND only if certain number of times (count) repetitions occurred.
- {min, max} is used to mention repetition count.
- {9} - min and max have same values.
- {9,} - min provided but maximum is infinity.
- {3, 5} - minimum to maximum repetion counts are provided.

<ins>*Code:*</ins>

```
/\d{15,16}/
```
<ins>*Output:*</ins>

> visa (**1234567890123456**) and amex (**123456789012345**) are credeit card providers.

## Grouping:
<a href="#regex-handbook"><b> Top </b></a>

- FIND the grouped words/expressions and captures them.
- FOUND captures can also be used in further expressions.
- Alternation can be done using pipe (|).
- Can be used for backreference during substitution.
- Repetitions can be applied on the group.
- ?: do not captures groups

<ins>*Code:*</ins>

```
/(plants)/
/(plants|trees)/
/<(b|i|em)>(.+)</\1>/
/^(.+), (.+)$/
/(\d\d\d\d){4}/
/(?:lion)/

```
<ins>*Output:*</ins>.   

> **plants** grow from seeds.   
> **trees** also grow from seeds.   
> **<i>italics</i>** is a HTML tag.   
> Ram, Mohan can be replaced with Mohan Ram using $2 $1.   
> **1234567890123456** is a credit card.
> lion lives in forest. **$1** eats meat.

## Anchors:
<a href="#regex-handbook"><b> Top </b></a>

- ^ beginning of string.
- $ end of string.
- /A beginning of string/data. never end of line breaks. used with multiline mode.
- /Z end of string/data. never end of line breaks. used with multiline mode.
- word means a-zA-Z0-9_. All other characters are boundaries.
- \b detects word boundary
- \B ignore word boundary

<ins>*Code:*</ins>

```
/^(men)/
/(men)$/
/\Afarm$^land\Z/
/\bland\b/
/\Bland\b/
```
<ins>*Output:*</ins>   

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

#### Lookahead True:

<ins>*Code:*</ins>

```
\w+(?= pradesh) - lookahead placed right
(?=\w+ pradesh)\w+ - lookahead placed left
```

<ins>*Output:*</ins>   

> **andhra** pradesh, **madhya** pradesh and **arunachal** pradesh are indian states.

#### Lookahead False:

<ins>*Code:*</ins>

```
/\w+(?! pradesh) - lookahead placed right
(?!\w+ pradesh)\w+ - lookahead placed left
```

<ins>*Output:*</ins>   

> andhra **pradesh**, madhya **pradesh** **and** arunachal **pradesh** **are** **indian** **states**.   

#### Lookback True:

<ins>*Code:*</ins>

```
/(?<=Mrs? )\b\w+\b/
```

<ins>*Output:*</ins>   

> Mr **Ram**, Mr **Babu**, Mrs **Selvi**, Ms Malar and Mrs **Madhu** are siblings.   

#### Lookback False:

<ins>*Code:*</ins>

```
/(?<!, )\b\w+\b/
```

<ins>*Output:*</ins>   

> **Kumar**, Ram; **Seth**, Raghu; **Babu**, Nirmal;   

#### Assertion Practical Examples:

<ins><b>Find duplicated word in single line:</b></ins>

<ins>*Code:*</ins>

```
(\b\w+\b)(?=.*\1)
```

<ins>*Output:*</ins>   

> Ram was born January and joined this company on February.   
> Raghu was born **January** and joined this company on January.   

<ins><b>Finding enclosed data:</b></ins>

<ins>*Code:*</ins>

```
(?<=\<).+(?=\>)
(?<=\<|"|').+(?=\>|"|')
```

<ins>*Output:*</ins>   

> Ram Kumar <**ram.kumar@nowhere.com**>   
> Raghu Seth <**raghu.seth@nowhere.com**>   
> Nirmal Babu <**nirmal.babu@nowhere.com**>   
> Ram Kumar <**ram.kumar@nowhere.com**>   
> Raghu Seth "**raghu.seth@nowhere.com**"   
> Nirmal Babu '**nirmal.babu@nowhere.com**'   

<ins><b>Numbers in Dates:</b></ins>

<ins>*Code:*</ins>

```
(?=\d{4}-\d{2}-\d{2})\d{4}
```

<ins>*Output:*</ins>   

> **2000**-01-01   

<ins><b>Password Validation:</b></ins>

<ins>*Code:*</ins>

```
(?=.*[a-z])(?=.*[A-Z])(?=.*[0-9])(?=.*[|~!@]).{8,}
```

<ins>*Output:*</ins>   

> **Re@dy2go**   

<ins><b>Finding Commented Lines:</b></ins>

<ins>*Code:*</ins>

```
/^(?!\s*#).*$/
```

<ins>*Output:*</ins>   

>  \#performing addition   
> **a=b+c**   
> \#performing subtraction   
> **a=b-c**   

---

### \*\*\* Thank You \*\*\* ###

```mermaid
graph TD
  A[Start] --> B{Decision}
  B -->|Yes| C[Finish]
  B -->|No| D[Alternate]
```
