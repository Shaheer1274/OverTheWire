# Level 3 to 4: hidden files

The password is in a hidden file inside the `inhere` directory. `ls -a` shows hidden files.

```bash
cd inhere
ls -a
cat ./...Hiding-From-You
```

## What I learned
- Files starting with `.` are hidden from a normal `ls`
- `./` avoids problems with unusual filenames
