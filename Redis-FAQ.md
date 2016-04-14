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
## Build the environment
```bash 
# redis-3.0.7
make
make install
```
```bash 
# hiredis-master
# link at Resource
make
make install
```
```bash 
# my client
# link at Resource
make
make install
./client

# if libhiredis.so.0.13: cannot open shared object file: No such file or directory
# see the resource for the details
ldconfig /usr/lib/
```
```bash
# Transparent huge pages must be disabled from your kernel. Use 
echo never > /sys/kernel/mm/transparent_hugepage/enabled 
# to disable them, and restart your Redis process.
```
```bash
# WARNING overcommit_memory is set to 0! Background save may fail under low memory condition. 
sysctl vm.overcommit_memory=1
```

```bash
# Create cluster with 1 replica per master
./redis-trib.rb create --replicas 1 127.0.0.1:7000 127.0.0.1:7001 \
127.0.0.1:7002 127.0.0.1:7003 127.0.0.1:7004 127.0.0.1:7005
```

## Monitoring
[Redis-audit](https://github.com/snmaynard/redis-audit)

[Redis-Sampler](https://github.com/antirez/redis-sampler)

```bundle install``` will take care of everything!

## Resource
[hiredis](https://github.com/redis/hiredis) This is the official C client. Support for the whole command set, pipelining, event driven programming. 

[hiredis-cluster](https://github.com/shinberg/cpp-hiredis-cluster)

[ldconfig](http://1.guotie.sinaapp.com/?p=222) ldconfig  creates  the  necessary links and cache to the most recent shared libraries found in the directories specified on the command line, in the file /etc/ld.so.conf, and in the trusted directories (/lib and /usr/lib).  The cache is used by the run-time linker, ld.so or ld-linux.so.  ldconfig checks the header and filenames of the libraries it encounters when determining which versions should have their links updated.

[About Monitoring](http://blog.nosqlfan.com/html/4166.html)