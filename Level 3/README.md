
# OverTheWire
## Bandit

### Level 2 → Level 3: Read a file containing spaces in its name.

**Objective:** Find the password for Bandit Level 3 stored in a file named `--spaces in this filename--` in the home directory.

### Commands Used

| Command | Description |
|---|---|
| `ls` | Lists files and directories. |
| `cat` | Displays file contents. |
| `ssh` | Connects securely to a remote server. |

### Steps Followed:

1. Logged in to the `bandit2` account using SSH.
2. Executed `ls` to list files in the home directory.
3. Located the file named `--spaces in this filename--`.
4. Executed `cat -- "--spaces in this filename--"` to read its contents.
5. Retrieved the password for `bandit3`.
6. Logged in to `bandit3` using SSH on port `2220`.

### Screenshots

**1. Listing files using ls**

![Listing Files](screenshots/step-1.png)

**2. Reading the file containing spaces**

![Reading File](screenshots/step-2.png)

**3. Successful login to Bandit Level 3**

![Successful Login](screenshots/step-3.png)

### Result

Successfully read a file containing spaces in its filename and logged in to Bandit Level 3.
