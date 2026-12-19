# Level 13 to 14: SSH keys

This level gives a private SSH key instead of a password. The next password can only be read by the user `bandit14`.

I saved the key on my own machine, restricted its permissions and logged in with it:

```bash
chmod 600 rsa_key
ssh -i rsa_key -p 2220 bandit14@bandit.labs.overthewire.org
cat /etc/bandit_pass/bandit14
```

## What I learned
- SSH can use a private and public key pair instead of a password
- SSH refuses a private key that other users can read, so `chmod 600` matters
