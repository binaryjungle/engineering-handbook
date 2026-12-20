# Vim Handbook

<table>
<tr>
<td align="center"><a href="#vim-modes"><b> Vim Modes </b></a></td>
<td align="center"><a href="#file-handling"><b> File Handling </b></a></td>
<td align="center"><a href="#navigation"><b> Navigation </b></a></td>
</tr>
<tr>
<td align="center"><a href="#edits"><b> Edits </b></a></td>
<td align="center"><a href="#visual-selections"><b> Visual Selections </b></a></td>
<td align="center"><a href="#find-and-replace"><b> Find and Replace </b></a></td>
</tr>
<tr>
<td align="center"><a href="#registers-and-marks"><b> Registers and Marks </b></a></td>
<td align="center"><a href="#windows-and-buffers"><b> Windows and Buffers </b></a></td>
<td align="center"><a href="#customize"><b> Customize </b></a></td>
</tr>
</table>


## Vim Modes
<a href="#vim-handbook"><b> Top </b></a>

| **Mode** | **Keystroke** |
| :--- | :--- |
| Normal | ESC or CTRL+c |
| Command | : (Colon) |
| Insert/Edit | i I o O a A |

## File Handling
<a href="#vim-handbook"><b> Top </b></a>

| **Mode** | **Keystroke** | **Description** |
| :--- | :--- | :--- |
| Command | :w | (SAVE) writes/saves changes to edited file name to disk |
| Command | :w new_filename.txt | (SAVE AS) writes/saves changes to new file name to disk |
| Command | :q | quit |
| Normal | CTRL+g | Shows File Name |
| Command | :e file_name.txt | Opens the provided file name |
| Command | :e TAB | Cycles and shows available file name to open |
| Terminal | vim file_name.txt +9 | opens the file and places cursor on line 9 |
| Terminal | vim file_name.txt +/searchword | opens the file and searches for the word and stays at first output |
| Terminal | vim file_name.txt +1,2d +%s/old/new/g +wq | perform vim open, deletes, replacement, save and quit in terminal itself |
| Terminal | vim file1.zip | opens the zipped file using vim and lists other files in archive |
| Normal | gf | open file names at any cursor position |
| Normal | gF | open file names at any cursor position and navigates to provided line number file_name:17 will navigate to line 17 |

## Navigation
<a href="#vim-handbook"><b> Top </b></a>

***Note***: 9 or n prefix means those man times navigation happens for the mentioned unit.

| **Mode** | **Keystroke** | **Text Objects** | **Description** |
| :--- | :--- | :--- | :--- |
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
<a href="#vim-handbook"><b> Top </b></a>

| **Mode** | **Keystroke** | **Description** |
| :--- | :--- | :--- |
| Normal | i | insert/edit mode at cursor position |
| Normal | I | insert/edit mode at line beginning |
| Normal | a | insert/edit mode after cursor position |
| Normal | A | insert/edit mode at line ending |
| Normal | o | insert/edit mode after current line |
| Normal | O | insert/edit mode before current line |
| Normal | yy | yanks/copies the line|
| Normal | yw yb ye y( y) y{ y} | yanks/copies the word, sentence or paragraph |
| Normal | y/word or y?word | yanks/copies from cursor till the searched word in forward or backward direction |
| Normal | p (lower) | paste the line, word, sentence or paragraph after cursor |
| Normal | P (upper) | paste the line, word, sentence or paragraph before cursor |
| Normal | dd | deletes the line |
| Normal | D | delete from cursor till end of line |
| Normal | dw db de d( d) d{ d} | delete the word, sentence or paragraph |
| Normal | d/word or d?word | delete from cursor till the searched word in forward or backward direction |
| Normal | s | insert/edit mode AFTER deleting character at cursor position |
| Normal | S or cc | insert/edit mode AFTER deleting the current line |
| Normal | cw cb ce c( c) c{ c} | insert/edit mode AFTER deleting word, sentence or paragraph |
| Normal | c/word c?word | insert/edit mode AFTER deleting text from cursor till the searched word in forward or backward direction |
| Normal | C | insert/edit mode AFTER deleting text from cursor till end of line |
| Normal | u | Undo last change |
| Normal | CTRL+r | Redo last change |
| Command | :e! | Undo all change till last saved point |
| Normal | x or 9x | (DELETE) deletes the character at cursor position |
| Normal | X or 9X | (BACKSPACE) deletes the character before cursor position |

## Visual Selections
<a href="#vim-handbook"><b> Top </b></a>

| **Mode** | **Keystroke** | **Description** |
| :--- | :--- | :--- |
| Normal | v | visual mode showing selected characters. |
| Normal | SHIT+v | visual mode showing selected lines. |
| Normal | CTRL+v | visual mode showing selected blocks. |
| Normal | d or x | deletes the selection |
| Normal | I | inserts before the selection |
| Normal | A | inserts after the selection |

## Find and Replace
<a href="#vim-handbook"><b> Top </b></a>

| **Mode** | **Keystroke** | **Description** |
| :--- | :--- | :--- |
| Command | /word | find the word after the cursor |
| Command | ?word | find the word before the cursor |
| Normal | n or N | find the next or previous occurence of the finding word |
| Normal | r | replaces the character ar cursor position |
| Normal | R | replaces every characters as we type from cursor position |
| Normal | * | read the word at cursor position (current word) and find the same word after the cursor |
| Normal | # | read the word at cursor position (current word) and find the same word before the cursor |
| Command | :s/old/new/g | in the line where cursor is, replaces the old word with new word |
| Command | :s/old/new/gc | in the line where cursor is, replaces the old word with new word globally and asks for confirmation |
| Command | :s/old/new/gi | in the line where cursor is, replaces the old word with new word globally ignoring case |
| Command | :%s/old/new/g | in whole file, replaces the old word with new word globally |

## Registers and Marks
<a href="#vim-handbook"><b> Top </b></a>

| **Mode** | **Keystroke** | **Description** |
| :--- | :--- | :--- |
| Normal | "ayy "byy | yanks/copies the line and registers in a or b  |
| Normal | "ap "bp | read register a or b and paste after the cursor |
| Normal | ma mb | marks the current line as a or b |
| Normal | 'a 'b | jumps to the line that is marks as a or b |
| Normal | '. | jumps to the last changed line |
| Normal | CTRL+o | moves to last navigated jumps in backward direction |
| Normal | CTRL+i | moves to last navigated jumps in forward direction |

## Windows and Buffers
<a href="#vim-handbook"><b> Top </b></a>

| **Mode** | **Keystroke** | **Description** |
| :--- | :--- | :--- |
| Command | :split | splits the same buffer into 2 windows |
| Command | :new file_name.txt | creates new window with provided file name |
| Normal | CTRL+w w | cycles through open windows after new/split commands |
| Normal | CTRL+w c | closes the active window |
| Command | :ls | list all open buffers  |
| Command | :bd :bd file_name.txt | deletes the active buffer or buffer with provided file name |
| Command | :bn | moves to next buffer |
| Command | :bp | moves to previous buffer |
| Command | :b file_name.txt | move to named buffer |
| Command | :b 9 | move to numbered buffer shown in ls comand |
| Command | :e! | reloads same file after undo to last saved point |
| Command | :r file1.txt OR :-1r file2.txt | paste content of provided file name into editing file |
| Command | :r !ls | paste output of provided command after execution |
| Terminal | vim -d file1 file2 | opens 2 files in diff mode |
| Command | :diffsplit file2 | opens current file and file2 in diff mode and compares horizontally |
| Command | :vert diffsplit file2 | opens current file and file2 in diff mode and compares vertically |
| Normal | d+o | diff obtain from right file into left file |
| Normal | d+p | diff put to right file from left file |
| Command | :set diffopt OR :set dip | shows all diff options |
| Command | :set dip+=vertical | set default diff view to vertical |

## Customize
<a href="#vim-handbook"><b> Top </b></a>

| **Mode** | **Keystroke** | **Description** |
| :--- | :--- | :--- |
| Command | :set number | shows line number on the left |
| Command | :set nonumber | hides line number on the left |
| Command | :noremap <SPACE> <C-F> | remap CTRL+f to space |
| Command | :noremap <TAB> )| remap sentance navigation from ) to TAB |
| Command | :abb _vrmail `vaithyanathan.ramanathan@barclays.com` | creates shortcut for long text and can be used during editing |
| Insert | _vrmail + SPACE | the defined text gets typed |
| Insert | _vrmail(CTRL+v) | the abbreviated text gets typed |
| Command | :! TERMINAL_COMMANDS ARGUMENTS | vim buffer hides briefly and mentioned command gets executed |
| Command | :com! py ! python % | defined new command. first ! means overwrite other definitions if exists. second ! specifies command to be executed along with arguments. % means current file. |
| Command | :set ic | ignore case while searching any word |
| Command | :set hls | highlight searched word |
| Command | :set nohls | removes highlighting of searched word |
| Command | :noh | removes highlighting of searched word |
| Command | :set incsearch | search as you type and highlights the word |
| Command | :set clipboard=unnamedplus | vim shares system clipboard and vice-versa |
| Command | :syntax on | highlights syntax of editing file based on extension |
| Command | :colorscheme SCHEME_NAME | switches highlight colors based on different color schemes |
| Command | :colorscheme TAB | shows available color schemes in the server |

 
---

### \*\*\* Thank You \*\*\* ###

