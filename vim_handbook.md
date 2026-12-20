# Vim Handbook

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


## Vim Modes

| **Mode** | **Keystroke** |
| :--- | :--- |
| Normal | ESC or CTRL+c |
| Command | : (Colon) |
| i | : (Colon) |
| I | : (Colon) |
| a | : (Colon) |
| A | : (Colon) |
| o | : (Colon) |
| O | : (Colon) |
| s | : (Colon) |
| S or cc | : (Colon) |
| C | : (Colon) |

## File Handling

***Mode***: Command mode [ : ]

| **Keystroke** | **Description** |
| :--- | :--- |
| w | writes/saves changes to edited file name to disk (SAVE)|
| w new_filename.txt | writes/saves changes to new file name to disk (SAVE AS) |
| q | quit |
| CTRL+g | Shows File Name |
| e file_name.txt | Opens the provided file name |
| e TAB | Cycles and shows available file name to open |

## Navigation

***Mode***:

- Normal mode [after pressing ESC]
- 9 or n prefix means those man times navigation happens for the mentioned unit.

| **Keystroke** | **Navigation Unit** | **Description** |
| :--- | :--- | :--- |
| h or 9h | Letter | move cursor to LEFT of current letter |
| j or 9j | Letter | move cursor to DOWN of current letter |
| k or 9k | Letter | move cursor to UP of current letter |
| l or 9l | Letter | move cursor to RIGHT of current letter |
| e or 9e | Word | move cursor to END of current word |
| w or 9w | Word | move cursor to beginning of next word |
| b or 9b | Word | move cursor to beginning of previous word |
| ( 9( ) 9) | Sentence | move cursor to beginning of next/previous sentence |
| { 9{ } 9} | Paragraph | move cursor to beginning of next/previous paragraph |
| gg or 1G | Document | move cursor to first line |
| nG or :9 | Document | move cursor to Nth line |
| G | Document | move cursor to last line |
| CTRL+f | Page | move cursor by 1 page forward |
| CTRL+b | Page | move cursor by 1 page backward |

## Edits

***Mode***: Command mode [ : ]

| **Keystroke** | **Description** |
| :--- | :--- |
| yy | Yanks/Copies the line|
| yw yb ye y( y) y{ y} | Yanks/Copies the word, sentence or paragraph |
| y/word or y?word | Yanks/Copies the word, sentence or paragraph |
| p | Paste the line, word, sentence or paragraph after cursor |
| P | Paste the line, word, sentence or paragraph before cursor |
| dd | Deletes the line |
| D | Deletes from cursor till end of line |
| dw db de d( d) d{ d} | Deletes the word, sentence or paragraph |
| d/word or d?word | Deletes the word, sentence or paragraph |
| cc or S | Deletes line and enters to insert mode |
| cw cb ce c( c) c{ c} | Deletes word, sentence or paragraph and enters to insert mode |
| c/word c?word | Deletes word, sentence or paragraph and enters to insert mode |
| C | Deletes from cursor till end of line enters to insert mode |
| u | Undo last change |
| :e! | Undo last change |
| x or 9x | Deletes the character at cursor position |
| X or 9X | Deletes the character at cursor position |
| s | Deletes the character and enters to insert mode |

## Visual Selections

***Mode***: Command mode [ : ]

| **Keystroke** | **Description** |
| :--- | :--- |
| v | Visual mode showing selected characters. |
| SHIT+v | Visual mode showing selected lines. |
| CTRL+v | Visual mode showing selected blocks. |
| d or x | deletes the selection |
| I | inserts before the selection |
| A | inserts after the selection |

## Find Replace

***Mode***: Command mode [ : ]

| **Keystroke** | **Description** |
| :--- | :--- |
| /word | Find the word after the cursor |
| ?word | Find the word before the cursor |
| n or N | Find the next occurence of the finding word |
| * | Read the word at cursor position (current word) and find the same word after the cursor |
| # | Read the word at cursor position (current word) and find the same word before the cursor |
| s/old/new/g | In the line where cursor is, replaces the old word with new word |
| s/old/new/gc | In the line where cursor is, replaces the old word with new word globally and asks for confirmation |
| s/old/new/gi | In the line where cursor is, replaces the old word with new word globally ignoring case |
| %s/old/new/g | In whole file, replaces the old word with new word globally |

## Registers and Marks

***Mode***: Command mode [ : ]

| **Keystroke** | **Description** |
| :--- | :--- |
| "ayy "byy | Yanks/Copies the line and registers in a or b  |
| "ap "bp | Read register a or b and paste after the cursor |
| ma mb | Marks the current line as a or b |
| 'a 'b | Jumps to the line that is marks as a or b |
| '. | Jumps to the last changed line |
| CTRL+o | Moves to last navigated jump backward |
| CTRL+i | Moves to last navigated jump forward |

## Windows and Buffers

| **Keystroke** | **Description** |
| :--- | :--- |
| CTRL+w w | Yanks/Copies the line and registers in a or b  |
| CTRL+w c | Yanks/Copies the line and registers in a or b  |
| :ls | Yanks/Copies the line and registers in a or b  |
| :bd | Read register a or b and paste after the cursor |
| :bn | Marks the current line as a or b |
| :bp | Marks the current line as a or b |
| :b file_name.txt | Marks the current line as a or b |
| :b 9 | Marks the current line as a or b |
| :split | Marks the current line as a or b |
| :new | Marks the current line as a or b |
| :e! | Marks the current line as a or b |
| :r :-1r | Marks the current line as a or b |

## Customize

| **Keystroke** | **Description** |
| :--- | :--- |
| :set number | Yanks/Copies the line and registers in a or b  |
| :set nonumber | Yanks/Copies the line and registers in a or b  |
| :noremap <SPACE> <C-F> | Yanks/Copies the line and registers in a or b  |
| :noremap <TAB> )| Yanks/Copies the line and registers in a or b  |
| :abb _vrmail vaithyanathan.ramanathan@barclays.com | Yanks/Copies the line and registers in a or b  |
| _vrmail(CTRL+v) | Yanks/Copies the line and registers in a or b  |
| :! TERMINAL_COMMANDS ARGUMENTS | Yanks/Copies the line and registers in a or b  |
| :com! py ! python file_name.txt | Yanks/Copies the line and registers in a or b  |
|set ic ||
|set hls ||
|set nohls ||
|noh ||
|set incsearch ||
|set clipboard=unnamedplus||
|:syntax on||
|:colorscheme delak/morning||
|vim file_name.txt +9 ||
|vim file_name.txt +/searchword ||
|vim file_name.txt +/1,2d +%s/old/new/g +wq ||
vim -d file1 file2
:diffsplit file2
set diffopt [dip]
vert diffsplit file2
set dip+=vertical
 



