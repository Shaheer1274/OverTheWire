# Levels 0 to 3: reading files

## Level 0 to 1
Log in over SSH and read the `readme` file in the home directory.

```bash
ssh -p 2220 bandit0@bandit.labs.overthewire.org
cat readme
```

## Level 1 to 2
The file is named `-`, which commands treat as standard input. A relative path makes it clear that it is a file.

```bash
cat ./-
```

## Level 2 to 3
The filename starts with dashes and contains spaces. `--` ends option parsing and the quotes keep the name together.

```bash
cat -- "--spaces in this filename--"
```

## What I learned
- How to connect to a remote machine and look around
- Special characters and spaces in filenames change how a command reads them
