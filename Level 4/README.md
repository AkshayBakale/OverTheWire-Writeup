
# OverTheWire
## Bandit

### Level 3 → Level 4: Find a hidden file

**Objective:** Find the password for Bandit Level 4 stored in a hidden file inside the `inhere` directory.

### Commands Used

| Command | Description |
|---|---|
| `ls` | Lists files and directories. |
| `cd` | Changes the current directory. |
| `ls -a` | Lists all files, including hidden files. |
| `cat` | Displays file contents. |
| `ssh` | Connects securely to a remote server. |

### Steps Followed:

1. Logged in to the `bandit3` account using SSH.
2. Executed `ls` to locate the `inhere` directory.
3. Used `cd inhere` to enter the directory.
4. Executed `ls -a` to display hidden files.
5. Located the hidden file.
6. Used `cat` to read the hidden file and retrieve the password for `bandit4`.
7. Logged in to `bandit4` using SSH on port `2220`.

### Screenshots

**1. Listing the home directory**

![Home Directory](screenshots/step-1.png)

**2. Finding the hidden file**

![Hidden File](screenshots/step-2.png)

**3. Reading the hidden file**

![Reading File](screenshots/step-3.png)

**4. Successful login to Bandit Level 4**

![Successful Login](screenshots/step-4.png)

### Result

Successfully located and read the hidden file inside the `inhere` directory and logged in to Bandit Level 4.
