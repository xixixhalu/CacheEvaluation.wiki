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
```bash 
# if libhiredis.so.0.13: cannot open shared object file: No such file or directory
# see the resource for the details
ldconfig /usr/lib/
```

## Resource
[hiredis](https://github.com/redis/hiredis) This is the official C client. Support for the whole command set, pipelining, event driven programming. 

[ldconfig](http://1.guotie.sinaapp.com/?p=222)