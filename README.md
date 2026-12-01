# Lab 3A: Vim Editor

## Objective

Acting as a Linux administrator for Legend Technologies, maintain the company's HR employee records file using only the Vim editor on a Red Hat Enterprise Linux (RHEL) 10 server. By the end of the lab I should be able to:

- Navigate through files without using a mouse
- Switch between Vim modes
- Copy, paste, delete and modify records
- Search for specific information
- Perform individual and global text replacements
- Insert new records at different positions
- Save changes and exit Vim
- Exit Vim without saving unwanted modifications

## Skills Learned

- Moving around a file in Vim with keyboard motions instead of arrow keys or a mouse
- Switching between Normal, Insert, Replace and Command-line modes
- Searching forwards and backwards and stepping through matches
- Adding, copying, pasting, deleting and changing lines and words
- Single and global substitutions with `:s` and `:%s`
- Saving, quitting and discarding changes safely

## Environment

- **OS:** Red Hat Enterprise Linux 10 virtual machine
- **Editor:** Vim, run from GNOME Terminal as a standard user
- **Working file:** `~/vim_lab/HR/employees`

---

## Setup

| Task | Command | What it does |
|---|---|---|
| Create the lab directories | `mkdir -p ~/vim_lab/HR` | Creates `vim_lab` in the home directory with an `HR` directory inside it |
| Move into the HR directory | `cd ~/vim_lab/HR` | Changes the working directory |
| Create the employees file in Vim | `vim employees` | Opens a new file in Vim |
| Type the records | `i`, type the text, then `Esc` | Insert mode to enter the company header and the 25 employee records, then back to Normal mode |
| Save the file | `:w` | Writes the file to disk |

---

## Steps

### Exercise 1: Movement and Navigation

| Task | Command | What it does |
|---|---|---|
| 1.1 Move to the very beginning of the file | `gg` | Jumps to line 1 |
| 1.2 Move to the very bottom of the file | `G` | Jumps to the last line |
| 1.3 Move one line upward | `k` | Moves the cursor up one line |
| 1.4 Move one line downward | `j` | Moves the cursor down one line |
| 1.5 Move one character left and right | `h` / `l` | Moves the cursor one character left or right |
| 1.6 Move to the beginning of the next word | `w` | Jumps forward to the start of the next word |
| 1.7 Move to the beginning of the previous word | `b` | Jumps back to the start of the previous word |
| 1.8 Move to the beginning of the current line | `0` | Moves to column 1 |
| 1.9 Move to the end of the current line | `$` | Moves to the last character on the line |
| 1.10 Display line numbers | `:set number` | Shows a line number beside every line |

`gg`: the cursor is on the first character of the file at position **1,1**:

![gg to the top of the file](screenshots/01-gg-top-of-file.png)

`G`: the cursor jumps to the last record (Amanda) at **29,1**:

![G to the bottom of the file](screenshots/02-G-bottom-of-file.png)

`k`: one line up to Brian's record at **28,1**:

![k one line up](screenshots/03-k-one-line-up.png)

`j`: one line down, back to **29,1**:

![j one line down](screenshots/04-j-one-line-down.png)

`h`: one character left, at **29,42**:

![h one character left](screenshots/05-h-one-character-left.png)

`l`: one character right, at **29,43**:

![l one character right](screenshots/06-l-one-character-right.png)

`0`: back to the start of the line at **29,1**:

![0 to the start of the line](screenshots/07-0-start-of-line.png)

`$`: to the last character of the line at **29,43**:

![$ to the end of the line](screenshots/08-dollar-end-of-line.png)

`:set number`: every line is now numbered:

![:set number](screenshots/09-set-number.png)

### Exercise 2: Searching for Employees

| Task | Command | What it does |
|---|---|---|
| 2.1 Search forward for Michael | `/Michael` | Finds the next match of "Michael" below the cursor |
| 2.2 Search for all occurrences of Cloud | `/Cloud` | Highlights every match of "Cloud" in the file |
| 2.3 Go to the next search result | `n` | Jumps to the next match in the same direction |
| 2.4 Go to the previous search result | `N` (or `?Cloud`) | Jumps to the previous match |
| 2.5 Go to the bottom and search backward for Sarah | `G` then `?Sarah` | Searches upward from the end of the file |

`/Michael` finds and highlights Michael's record:

![/Michael](screenshots/10-search-Michael.png)

`/Cloud` highlights all six matches. Pressing `n` wraps past the last match ("search hit BOTTOM, continuing at TOP") to Mary's record at **8,14**:

![All occurrences of Cloud](screenshots/11-search-Cloud-all-occurrences.png)

`n` again moves to the next match on the same line at **8,31**:

![n to the next Cloud result](screenshots/12-n-next-Cloud-result.png)

Searching backward with `?Cloud` returns to the previous match at **8,14**:

![Previous Cloud result](screenshots/13-N-previous-Cloud-result.png)

`?Sarah` from the bottom of the file searches upward and lands on Sarah's record:

![?Sarah backward search](screenshots/14-backward-search-Sarah.png)

### Exercise 3: Adding Employee Records

| Task | Command | What it does |
|---|---|---|
| 3.1 Add a new line below Amanda | `/Amanda`, `o`, type `126 \| Samuel \| Linux Administrator \| IT`, `Esc` | Opens a new line below the cursor in Insert mode |
| 3.2 Insert a new employee above Daniel | `/Daniel`, `O`, type `100 \| Grace \| IT Director \| Management`, `Esc` | Opens a new line above the cursor in Insert mode |
| 3.3 Append " - HEAD OFFICE" to the company name | `gg`, `A`, type ` - HEAD OFFICE`, `Esc` | Appends text at the end of the line |
| 3.4 Insert a STATUS line above EMPLOYEE RECORDS | `/EMPLOYEE`, `O`, type the STATUS line, `Esc` | Adds a new line above the heading |
| 3.5 Add `#` at the beginning of the separator line | `I`, type `#`, `Esc` | Inserts text at the first character of the line |
| 3.6 Append a period to the STATUS line | `A`, type `.`, `Esc` | Appends at the end of the line |

The file now shows "- HEAD OFFICE" on the company line, a new STATUS line above EMPLOYEE RECORDS, Grace (100) above Daniel and Samuel (126) below Amanda:

![New records added](screenshots/15-new-records-added.png)

### Exercise 4: Copy, Paste and Delete

| Task | Command | What it does |
|---|---|---|
| 4.1 Copy Daniel's record | `/Daniel`, `yy` | Yanks (copies) the whole line |
| 4.2 Paste it below Daniel | `p` | Puts the copied line below the cursor |
| 4.3 Delete the duplicated record | `dd` | Deletes the current line |
| 4.4 Copy Sarah's record | `/Sarah`, `yy` | Yanks the whole line |
| 4.5 Paste it above Sarah | `P` | Puts the copied line above the cursor |
| 4.6 Delete the duplicated Sarah record | `dd` | Deletes the current line |
| 4.7 Delete Peter's record | `/Peter`, `dd` | Removes the resigned employee's line |
| 4.8 Delete the word Technical from Karen's title | `/Technical`, `dw` | Deletes from the cursor to the start of the next word |
| 4.9 Delete the final letter from Amanda's name | `/Amanda`, `e`, `x` | Moves to the end of the word and deletes one character |

`yy` and `p` on Daniel's record: the copied line is pasted directly below the original:

![yy and p on Daniel's record](screenshots/16-yank-paste-Daniel.png)

### Exercise 5: Change and Replace

| Task | Command | What it does |
|---|---|---|
| 5.1 Change Michael's name to Matthew | `/Michael`, `cw`, type `Matthew`, `Esc` | Changes the word under the cursor |
| 5.2 Change Mary's title and department | `/Cloud Engineer`, `c$`, type `Senior Cloud Engineer \| Cloud`, `Esc` | Changes from the cursor to the end of the line |
| 5.3 Replace Nancy's entire record | `/Nancy`, `cc`, type `117 \| Nancy \| Data Scientist \| Data`, `Esc` | Changes the whole line |
| 5.4 Change David's ID from 110 to 115 | `/110`, move to the `0`, `r5` | Replaces a single character |
| 5.5 Use Replace mode to change Steven to Edward | `/Steven`, `R`, type `Edward`, `Esc` | Overtypes characters in Replace mode |
| 5.6 Correct Amanda's name | `/Amand`, `ea`, type `a`, `Esc` | Appends the missing letter at the end of the word |

### Exercise 6: Global Text Substitution

| Task | Command | What it does |
|---|---|---|
| 6.1 Replace every Security with Cybersecurity | `:%s/Security/Cybersecurity/g` | Substitutes every match on every line |
| 6.2 Replace every Support with Technical Support | `:%s/Support/Technical Support/g` | Substitutes every match on every line |
| 6.3 Change every standalone IT to Information Technology | `:%s/\<IT\>/Information Technology/g` | `\<` and `\>` match whole words only |
| 6.4 Replace Site Reliability Eng. | `:%s/Site Reliability Eng\./Site Reliability Engineer/` | `\.` matches a literal period |

### Exercise 7: Saving and Quitting

| Task | Command | What it does |
|---|---|---|
| 7.1 Save without exiting | `:w` | Writes changes and stays in Vim |
| 7.2 Exit Vim normally | `:q` | Quits when there are no unsaved changes |
| 7.3 Reopen the employee records | `vim employees` | Opens the file again |
| 7.4 Delete the first five lines | `gg`, `5dd` | Deletes five lines from the top |
| 7.5 Exit without saving | `:q!` | Quits and discards the changes |
| 7.6 Confirm the first five lines still exist | `vim employees` | The header lines are back, because nothing was saved |
| 7.7 Save and exit | `:wq` | Writes and quits |
| 7.8 Save and exit another way | `:x` | Writes only if there are changes, then quits |

---

## Objectives Achieved

At the end of this lab, I was able to navigate through files without using a mouse, follow the instructions step by step, copy and paste, delete and modify records, and switch between the Vim modes.

| Objective | Shown by | Proof |
|---|---|---|
| Navigate through files without using a mouse | `gg`, `G`, `k`, `j`, `h`, `l`, `w`, `b`, `0`, `$`, `:set number` | Cursor positions 1,1, 29,1, 28,1, 29,42, 29,43 and numbered lines (screenshots 01 to 09) |
| Switch between Vim modes | `i`, `o`, `O`, `A`, `I`, `R`, `Esc`, `:` | Text typed in Insert mode, edits made from Normal mode and commands run from the command line (screenshots 09, 10 and 15) |
| Copy, paste, delete and modify records | `yy`, `p`, `P`, `dd`, `dw`, `x`, `cw`, `cc`, `r` | Daniel's record copied and pasted below itself (screenshot 16), Exercises 4 and 5 |
| Search for specific information | `/Michael`, `/Cloud`, `n`, `?Cloud`, `?Sarah` | Michael, every Cloud match and Sarah found (screenshots 10 to 14) |
| Perform individual and global replacements | `r`, `R`, `:%s///g` | Exercises 5 and 6 |
| Insert new records at different positions | `o`, `O`, `A` | Grace added above Daniel, Samuel below Amanda, HEAD OFFICE and STATUS lines added (screenshot 15) |
| Save changes and exit Vim | `:w`, `:q`, `:wq`, `:x` | Exercise 7, and the file reopened with Exercise 3's changes kept (screenshots 15 and 16) |
| Exit without saving unwanted changes | `:q!` | Exercise 7 |

**Result:** The Legend Technologies employee records file was created, navigated, searched and edited entirely from the keyboard in Vim on RHEL 10.


