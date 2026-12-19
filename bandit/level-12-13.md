# Level 12 to 13: nested compression

The data has been compressed many times in different formats. I copied it to my machine with `scp`, then used `file` after each step to see what came next.

```bash
scp -P 2220 bandit12@bandit.labs.overthewire.org:data.txt .
xxd -r data.txt data.bin      # the file is a hex dump
file data.bin                 # shows the current format
```

| Format | Extract with |
|---|---|
| gzip | `gzip -d file.gz` or `gunzip file.gz` |
| bzip2 | `bzip2 -d file.bz2` or `bunzip2 file.bz2` |
| tar | `tar xf file.tar` |

`gzip -d -S .out file.out` handles a file that does not end in `.gz`.
