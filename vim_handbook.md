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
| Insert/Edit | i I o O a A |

## File Handling

***Mode***: Command mode [ : ]

| **Mode** | **Keystroke** | **Description** |
| :--- | :--- | :--- |
| Command | w | (SAVE) writes/saves changes to edited file name to disk |
| Command | w new_filename.txt | (SAVE AS) writes/saves changes to new file name to disk |
| Command | q | quit |
| Normal | CTRL+g | Shows File Name |
| Command | e file_name.txt | Opens the provided file name |
| Command | e TAB | Cycles and shows available file name to open |

## Navigation

***Mode***:

- Normal mode [after pressing ESC]
- 9 or n prefix means those man times navigation happens for the mentioned unit.

| Normal | **Keystroke** | **Text Objects** | **Description** |
| Normal | :--- | :--- | :--- |
| Normal | h or 9h | Letter | move cursor to LEFT of current letter |
| Normal | j or 9j | Letter | move cursor to DOWN of current letter |
| Normal | k or 9k | Letter | move cursor to UP of current letter |
| Normal | l or 9l | Letter | move cursor to RIGHT of current letter |
| Normal | e or 9e | Word | move cursor to END of current word |
| Normal | w or 9w | Word | move cursor to beginning of next word |
| Normal | b or 9b | Word | move cursor to beginning of previous word |
| Normal | ( 9( ) 9) | Sentence | move cursor to beginning of next/previous sentence |
| Normal | { 9{ } 9} | Paragraph | move cursor to beginning of next/previous paragraph |
| Normal | gg or 1G | Document | move cursor to first line |
| Normal | nG or :9 | Document | move cursor to Nth line |
| Normal | G | Document | move cursor to last line |
| Normal | CTRL+f | Page | move cursor by 1 page forward |
| Normal | CTRL+b | Page | move cursor by 1 page backward |

## Edits

***Mode***: Command mode [ : ]

| Normal | **Keystroke** | **Description** |
| Normal | :--- | :--- |
| Normal | i | : (Colon) |
| Normal | I | : (Colon) |
| Normal | a | : (Colon) |
| Normal | A | : (Colon) |
| Normal | o | : (Colon) |
| Normal | O | : (Colon) |
| Normal | s | : (Colon) |
| Normal | S or cc | : (Colon) |
| Normal | C | : (Colon) |
| Normal | yy | Yanks/Copies the line|
| Normal | yw yb ye y( y) y{ y} | Yanks/Copies the word, sentence or paragraph |
| Normal | y/word or y?word | Yanks/Copies the word, sentence or paragraph |
| Normal | p | Paste the line, word, sentence or paragraph after cursor |
| Normal | P | Paste the line, word, sentence or paragraph before cursor |
| Normal | dd | Deletes the line |
| Normal | D | Deletes from cursor till end of line |
| Normal | dw db de d( d) d{ d} | Deletes the word, sentence or paragraph |
| Normal | d/word or d?word | Deletes the word, sentence or paragraph |
| Normal | cc or S | Deletes line and enters to insert mode |
| Normal | cw cb ce c( c) c{ c} | Deletes word, sentence or paragraph and enters to insert mode |
| Normal | c/word c?word | Deletes word, sentence or paragraph and enters to insert mode |
| Normal | C | Deletes from cursor till end of line enters to insert mode |
| Normal | u | Undo last change |
| Normal | :e! | Undo last change |
| Normal | x or 9x | Deletes the character at cursor position |
| Normal | X or 9X | Deletes the character at cursor position |
| Normal | s | Deletes the character and enters to insert mode |

## Visual Selections

***Mode***: Command mode [ : ]

| Normal | **Keystroke** | **Description** |
| Normal | :--- | :--- |
| Normal | v | Visual mode showing selected characters. |
| Normal | SHIT+v | Visual mode showing selected lines. |
| Normal | CTRL+v | Visual mode showing selected blocks. |
| Normal | d or x | deletes the selection |
| Normal | I | inserts before the selection |
| Normal | A | inserts after the selection |

## Find Replace

***Mode***: Command mode [ : ]

| Command | **Keystroke** | **Description** |
| Command | :--- | :--- |
| Command | /word | Find the word after the cursor |
| Command | ?word | Find the word before the cursor |
| Command | n or N | Find the next occurence of the finding word |
| Command | * | Read the word at cursor position (current word) and find the same word after the cursor |
| Command | # | Read the word at cursor position (current word) and find the same word before the cursor |
| Command | s/old/new/g | In the line where cursor is, replaces the old word with new word |
| Command | s/old/new/gc | In the line where cursor is, replaces the old word with new word globally and asks for confirmation |
| Command | s/old/new/gi | In the line where cursor is, replaces the old word with new word globally ignoring case |
| Command | %s/old/new/g | In whole file, replaces the old word with new word globally |

## Registers and Marks

***Mode***: Command mode [ : ]

| Normal | **Keystroke** | **Description** |
| Normal | :--- | :--- |
| Normal | "ayy "byy | Yanks/Copies the line and registers in a or b  |
| Normal | "ap "bp | Read register a or b and paste after the cursor |
| Normal | ma mb | Marks the current line as a or b |
| Normal | 'a 'b | Jumps to the line that is marks as a or b |
| Normal | '. | Jumps to the last changed line |
| Normal | CTRL+o | Moves to last navigated jump backward |
| Normal | CTRL+i | Moves to last navigated jump forward |

## Windows and Buffers

| Command | **Keystroke** | **Description** |
| Command | :--- | :--- |
| Command | CTRL+w w |   |
| Command | CTRL+w c | Yanks/Copies the line and registers in a or b  |
| Command | :ls | Yanks/Copies the line and registers in a or b  |
| Command | :bd | Read register a or b and paste after the cursor |
| Command | :bn | Marks the current line as a or b |
| Command | :bp | Marks the current line as a or b |
| Command | :b file_name.txt | Marks the current line as a or b |
| Command | :b 9 | Marks the current line as a or b |
| Command | :split | Marks the current line as a or b |
| Command | :new | Marks the current line as a or b |
| Command | :e! | Marks the current line as a or b |
| Command | :r :-1r | Marks the current line as a or b |

## Customize

| Command | **Keystroke** | **Description** |
| Command | :--- | :--- |
| Command | :set number | Yanks/Copies the line and registers in a or b  |
| Command | :set nonumber | Yanks/Copies the line and registers in a or b  |
| Command | :noremap <SPACE> <C-F> | Yanks/Copies the line and registers in a or b  |
| Command | :noremap <TAB> )| Yanks/Copies the line and registers in a or b  |
| Command | :abb _vrmail vaithyanathan.ramanathan@barclays.com | Yanks/Copies the line and registers in a or b  |
| Command | _vrmail(CTRL+v) | Yanks/Copies the line and registers in a or b  |
| Command | :! TERMINAL_COMMANDS ARGUMENTS | Yanks/Copies the line and registers in a or b  |
| Command | :com! py ! python file_name.txt | Yanks/Copies the line and registers in a or b  |
| Command |set ic ||
| Command |set hls ||
| Command |set nohls ||
| Command |noh ||
| Command |set incsearch ||
| Command |set clipboard=unnamedplus||
| Command |:syntax on||
| Command |:colorscheme delak/morning||
| Command |vim file_name.txt +9 ||
| Command |vim file_name.txt +/searchword ||
| Command |vim file_name.txt +/1,2d +%s/old/new/g +wq ||
| Command vim -d file1 file2
| Command :diffsplit file2
| Command set diffopt [dip]
| Command vert diffsplit file2
| Command set dip+=vertical
 



