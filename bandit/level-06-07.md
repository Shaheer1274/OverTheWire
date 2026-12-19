# Level 6 to 7: searching the whole server

The file could be anywhere. It is 33 bytes, owned by user `bandit7` and group `bandit6`.

```bash
find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
cat /var/lib/dpkg/info/bandit7.password
```

Without `2>/dev/null` the result is buried in "Permission denied" errors.

- `0` is standard input, `1` is standard output, `2` is standard error
- `/dev/null` throws away anything sent to it
