
# OverTheWire
## Bandit

### Level 1 → Level 2: Read a file named -

**Objective:** Find the password for Bandit Level 2 stored in a file named `-` in the home directory.

### Commands Used

| Command | Description |
|---|---|
| `ls` | Lists files and directories. |
| `cat` | Displays file contents. |
| `ssh` | Connects to a remote server securely. |

### Steps Followed:

1. Logged in to the `bandit1` account using SSH.
2. Executed `ls` to list the files in the home directory.
3. Located the file named `-`.
4. Executed `cat ./-` to read the file contents.
5. Retrieved the password for `bandit2`.
6. Logged in to `bandit2` using SSH on port `2220`.

### Screenshots

**1. Listing files using ls**

![Listing Files](screenshots/step-1.png)

**2. Reading the file named -**

![Reading File](screenshots/step-2.png)

**3. Successful login to Bandit Level 2**

![Successful Login](screenshots/step-3.png)

### Result

Successfully read the password from the file named `-` and logged in to Bandit Level 2.
