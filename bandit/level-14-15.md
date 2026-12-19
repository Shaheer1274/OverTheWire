# Level 14 to 15: netcat

Submit the current password to port 30000 on localhost.

```bash
nc localhost 30000
```

## My mistake
I first ran this on my own machine and the connection was refused. `localhost` always means the machine you are on, so it had to be run from the Bandit server.

Setting up my own listener with `nc -l -p 30000` did help me see how netcat works: it sends raw data over TCP or UDP.
