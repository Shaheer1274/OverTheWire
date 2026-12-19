# Level 8 to 9: sort and uniq

The password is the only line that appears once.

```bash
sort data.txt | uniq -u
```

`uniq` only compares lines that are next to each other, so the file must be sorted first.

- `uniq -u` prints lines that are not repeated
- `uniq -c` counts how often each line appears

**Tip:** start broad with the data, then narrow it down one pipe at a time.
