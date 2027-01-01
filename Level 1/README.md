
# OverTheWire
## Bandit

### Level 0 → Level 1: Find the password stored in the readme file.

**Objective:** Find the password for Bandit Level 1 from a file named `readme` located in the home directory.

### Commands Used

| Command | Description |
|---|---|
| `ls` | Lists files and directories. |
| `cat` | Displays file contents. |
| `ssh` | Connects to a remote server securely. |

### Steps Followed:

1. Logged in to the `bandit0` account using SSH.
2. Executed `ls` to list the files in the home directory.
3. Located the `readme` file.
4. Executed `cat readme` to read the file contents.
5. Retrieved the password for `bandit1`.
6. Logged in to `bandit1` using SSH on port `2220`.

### Screenshots

**1. Listing files using ls**

![Listing Files](screenshots/step-1.png)

**2. Reading the readme file**

![Reading File](screenshots/step-2.png)

**3. Successful login to Bandit Level 1**

![Successful Login](screenshots/step-3.png)

### Result

Successfully found the password stored in the `readme` file and logged in to Bandit Level 1.
