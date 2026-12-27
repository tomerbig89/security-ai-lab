# Linux cheatsheet (Bandit)

| Command | What it does | Example I ran |
| --- | --- | --- |
| `ssh user@host -p PORT` | Log into another computer securely | `ssh bandit0@bandit.labs.overthewire.org -p 2220` |
| `ls` | List the files in the current folder | `ls` |
| `cat FILE` | Show what's inside a file | `cat readme` |
| `./NAME` | Point to a file in the current folder by path, so odd names like `-` are read as files | `cat ./-` |
| `"name with spaces"` or `name\ with\ spaces` | Quotes OR backslashes make a name with spaces one argument (one is enough) | `cat "spaces in this filename"` |
| `--` | "End of options": everything after is a filename, even if it starts with `-` | `cat -- "--weird name--"` |
| `cd FOLDER` / `cd ..` | Move into a folder / back up one level | `cd inhere` |
| `ls -a` | List ALL files, including hidden ones (names starting with `.`) | `ls -a` |
| `man COMMAND` | Read a command's manual (`/word` to search, `q` to quit) | `man ls` |
| `file NAME` | Tell what type a file is (text vs binary "data"); can guess wrong | `file ./*` |
| `*` | Wildcard: all files in the folder | `file ./*` |
| `ls -l` / `ls -lh` | Long list with sizes (bytes / human-readable) | `ls -lh` |
| `cat A B C` | Print several files back to back (no separator between them) | `cat ./-file02 ./-file07` |
| `find . -type f -size 1033c` | Search here and in all subfolders for files of exactly 1033 bytes (`c` = bytes) | level 5 |
| `find / -user X -group Y 2>/dev/null` | Search the whole computer by owner/group; `2>/dev/null` hides the "Permission denied" errors | level 6 |
| `cat path/to/file` | Open a file in another folder without `cd`-ing into it | `cat ./maybehere07/.file2` |
| `Ctrl+C` | Stop a command that's stuck or running | after `cat -` hung |

## Concepts
- **Port:** the "apartment number" of a program on a computer (SSH usually 22, websites 443). One port can serve many connections at once.
- **Home folder (`~`):** the folder you start in after logging in.
- **Hidden files** start with a dot. `.` is the current folder and `..` is the parent folder; they show up in `ls -a`.
- **Colors in `ls`:** folders show in color (e.g. purple/blue), regular files in white.
- **`.` = the current folder.** `./-` means "the file called - right here". A plain `-` means "read from the keyboard" to many commands.

## Progress
- Level 0 → 1: done
- Level 1 → 2: done
- Level 2 → 3: done
- Level 3 → 4: done
- Level 4 → 5: done
- Level 5 → 6: done
- Level 6 → 7: done (Bandit target reached)

## Terminal shortcuts (Mac)
- `↑` : bring back the previous command
- `Option + click` : move the cursor to where you click on the line
- `Ctrl+A` / `Ctrl+E` : jump to the start / end of the line
- `Option + ←/→` : jump one word left / right
- `Tab` : auto-complete a file name
- `Ctrl+_` (Ctrl+Shift+minus) : undo the last edit on the line (Cmd+Z doesn't work here)
- `Ctrl+W` : delete the previous word · `Ctrl+U` : clear the whole line
- Careful: `Ctrl+Z` does NOT undo. It pauses the running program; type `fg` to bring it back
- Later: a shell function in `~/.zshrc` like `bandit() { ssh bandit$1@bandit.labs.overthewire.org -p 2220; }` so `bandit 3` logs into level 3
