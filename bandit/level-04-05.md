# Level 4 to 5: finding the readable file

`inhere` contains ten files, `-file00` to `-file09`. Only one is human readable.

I opened them one at a time until `-file07` showed readable text:

```bash
cat ./-file07
```

A faster way is to check all the file types at once:

```bash
file ./*
```
