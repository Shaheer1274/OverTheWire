# Level 11 to 12: ROT13

The password is in ROT13, which moves each letter 13 places through the alphabet. A becomes N and Z becomes M.

```bash
cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

## Other uses of tr
```bash
tr -s ' '      # squeeze repeated spaces into one
tr -d '0-9'    # delete all digits
tr ':' '-'     # replace one character with another
```
