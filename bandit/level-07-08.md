# Level 7 to 8: grep

`data.txt` is very large, but the password is next to the word `millionth`.

```bash
grep "millionth" data.txt
```

I first used `cat data.txt | grep "millionth"`. It works, but `grep` can read the file itself.
