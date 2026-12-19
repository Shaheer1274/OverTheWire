# Level 5 to 6: searching by file properties

The password file is human readable, 1033 bytes in size and not executable.

```bash
find . -type f -size 1033c ! -executable
```

- `-type f` matches regular files
- `-size 1033c` matches the size in bytes
- `! -executable` leaves out executable files
