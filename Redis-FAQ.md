redis-3.0.7
## Frequently Used Commands
```bash
# Start the server with specified config file
# redis-server <path to conf>
redis-server config/redis.conf
```
```bash
# Shutdown the server
redis-cli shutdown
# The server will save the final RDB snapshot on the current directory before exiting
```
## Resource
[hiredis](https://github.com/redis/hiredis) This is the official C client. Support for the whole command set, pipelining, event driven programming. 