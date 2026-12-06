
# Linux Basics 🐧

My Linux learning notes as part of my Cybersecurity journey.

## 1. Basic Linux Commands

| Command | Description | Example |
|---|---|---|
| `whoami` | Shows the current username | `whoami` |
| `echo` | Displays specified text | `echo "Hello Linux"` |
| `ls` | Lists files and folders | `ls` |
| `cd` | Changes directory | `cd Documents` |
| `cat` | Displays file contents | `cat notes.txt` |
| `pwd` | Shows the current working directory | `pwd` |
| `find` | Searches for files by name | `find -name "passwords.txt"` |
| `grep` | Searches for specific text inside files | `grep "password123" passwords.txt` |

## 2. Linux Operators

Operators are special characters used to combine commands or control how commands are executed.

### `&` – Background execution

Runs a command in the background without waiting for it to finish.

Example:
```bash
sleep 100 &
```

### `&&` – Command chaining

Runs the second command only if the first command succeeds.

Example:
```bash
mkdir test && cd test
```

### `>` – Output redirection (Overwrite)

Redirects command output into a file. Overwrites existing content.

Example:
```bash
echo "Hello" > notes.txt
```

### `>>` – Output redirection (Append)

Adds command output to the end of a file without deleting existing content.

Example:
```bash
echo "Linux Basics" >> notes.txt
```

## 3. Learning Progress

- [x] Basic Linux commands
- [x] Linux operators
- [ ] File permissions
- [ ] User and group management
- [ ] Process management
- [ ] Networking commands

---

Goal: Learning Linux fundamentals for Cybersecurity and SOC Analyst skills.
