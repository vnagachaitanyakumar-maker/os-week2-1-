# Operating Systems Lab – Experiment 02(1)

## Experiment Name
Linux File Permissions, Ownership and umask Commands

## Aim
To create a file and understand Linux file permissions, ownership management and default permission settings using Linux commands.

## Commands Used

| S.No | Command | Description |
|---|---|---|
| 1 | `touch file1.txt` | Creates an empty file. |
| 2 | `ls -l file1.txt` | Displays file permissions and details. |
| 3 | `chmod u+x file1.txt` | Adds execute permission for the owner. |
| 4 | `chmod u-w file1.txt` | Removes write permission from the owner. |
| 5 | `chmod g+w file1.txt` | Adds write permission for the group. |
| 6 | `chmod o-r file1.txt` | Removes read permission from others. |
| 7 | `chmod 777 file1.txt` | Gives all permissions to everyone. |
| 8 | `chmod 555 file1.txt` | Gives read and execute permissions to everyone. |
| 9 | `chmod 644 file1.txt` | Gives read and write permissions to owner and read permission to others. |
| 10 | `whoami` | Displays the current username. |
| 11 | `sudo chown $USER file1.txt` | Changes file ownership to the current user. |
| 12 | `umask` | Displays the current file creation mask. |
| 13 | `umask 022` | Sets the default permission mask to 022. |

## Permission Explanation

Linux file permissions:

- **r** – Read permission
- **w** – Write permission
- **x** – Execute permission

Permission categories:

- **u** – User (Owner)
- **g** – Group
- **o** – Others

## Steps to Execute

1. Open Ubuntu terminal.
2. Create a file using the `touch` command.
3. Check file permissions using `ls -l`.
4. Modify permissions using `chmod`.
5. Check the current username using `whoami`.
6. Change file ownership using `chown`.
7. Check and modify the umask value.
8. Verify the changes using `ls -l` and `umask`.

## Result

Successfully executed Linux commands to create files, modify file permissions, change file ownership and manage default file creation permissions using umask.
