# Level 10 to 11: Base64

The password is encoded in Base64.

```bash
base64 -d data.txt
```

- Base64 turns binary data into text so it can pass through text-only channels such as email
- Each Base64 character represents 6 bits, so 4 characters hold 3 bytes
- It is encoding, not encryption: anyone can decode it
