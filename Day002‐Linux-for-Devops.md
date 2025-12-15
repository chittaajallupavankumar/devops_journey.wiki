#  1. Affirmation of the Day: 

**Every command I learn today brings me closer to expert-level DevOps mastery.**

***

* Keep laptop charged and ready.
* Have a notebook or digital note app open for jotting down key points.
* Ensure good internet connection.

***

#  2. Linux Basics Notes

## Why Learn Linux for DevOps?
- 90%+ of cloud servers, containers (Docker), orchestration (Kubernetes) run on Linux.
- Commands are essential for scripting, automation, troubleshooting.

## Linux File System Structure (Hierarchy)
Everything starts from root `/`. It's a tree-like structure (invert of Windows C:\).

Key Directories:
- `/` : Root directory (top-level).
- `/bin` : Essential binaries/commands (ls, cd, etc.).
- `/etc` : Configuration files (system settings).
- `/home` : User home directories (e.g., /home/pavan).
- `/var` : Variable data (logs, temporary files – /var/log).
- `/usr` : User programs and data (installed software).
- `/tmp` : Temporary files (cleared on reboot).
- `/opt` : Optional/add-on software.
- `/dev` : Device files (hard drives, etc.).
- `/proc` : Virtual filesystem for process info.
- `/boot` : Bootloader files (kernel, etc. – don't touch!).

Command to view structure: `tree -L 2 /` (if tree installed) or `ls -l /`.

<img width="1817" height="1001" alt="image" src="https://github.com/user-attachments/assets/2fb4308a-a44a-4b7a-a060-32280b6e1905" />

<img width="728" height="590" alt="image" src="https://github.com/user-attachments/assets/21d05ef7-7323-496e-87f6-5db22dac9cb8" />

<img width="1000" height="647" alt="image" src="https://github.com/user-attachments/assets/4a9f7d01-0e7c-4f3b-b2e4-62f2340da075" />


## Basic Linux Commands Cheat Sheet
| Command     | Description                          | Example                  | Options/Notes |
|-------------|--------------------------------------|--------------------------|---------------|
| pwd        | Print Working Directory             | pwd                     | Shows current path |
| ls         | List files/directories              | ls -l (detailed), ls -a (hidden) | ls -la (both) |
| cd         | Change Directory                    | cd /home, cd .. (up), cd ~ (home) | cd (go home) |
| mkdir      | Make Directory                      | mkdir newfolder         | mkdir -p /path/to/nested |
| rmdir      | Remove empty Directory              | rmdir folder            | Use rm -r for non-empty |
| touch      | Create empty file / update timestamp| touch file.txt          |               |
| cp         | Copy files/directories              | cp file.txt newfile.txt | cp -r folder newfolder |
| mv         | Move/Rename                         | mv file.txt /path/      |               |
| rm         | Remove files/directories            | rm file.txt, rm -r folder | -f to force |
| cat        | View file content                   | cat file.txt            |               |
| echo       | Print text                          | echo "Hello" > file.txt |               |
| man        | Manual for commands                 | man ls                  |               |

### Hidden files start with . (e.g., .bashrc).

[linux-commands-cheat-sheet-pdf.pdf](https://github.com/user-attachments/files/24155965/linux-commands-cheat-sheet-pdf.pdf)

# 3. commands

* `pwd`                   # See where you are
* `ls -la`                # List all detailed
* `cd /`                  # Go to root
* `ls`                    # List root contents
* `cd ~`                  # Go home
* `mkdir devops-practice` #Create a directory named devops-practice
* cd devops-practice
* touch testfile.txt
* echo "Hello DevOps!" > testfile.txt
* cat testfile.txt     # View content
* cp testfile.txt backup.txt
* mv backup.txt renamed.txt
* ls -l
* rm renamed.txt
* cd ..
* rmdir devops-practice  # Only if empty (use rm -r if not)