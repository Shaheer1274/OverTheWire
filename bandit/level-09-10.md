# Level 9 to 10: strings

`data.txt` is mostly binary. The password is human readable and comes after several `=` characters.

```bash
strings data.txt | grep "="
```

`strings` prints only the readable text in a file, and the pipe sends it to `grep`.
