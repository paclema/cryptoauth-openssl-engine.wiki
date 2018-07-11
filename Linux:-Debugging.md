# To use Linux DDD Gui for GDB #
* ddd ./apps/openssl

After DDD Gui initializes, set the arguments in the console window:

```
(gdb) set args ecparam -out ec_key.pem -name prime256v1 -genkey
(gdb) run
WARNING: can't open config file: /usr/local/ssl/openssl.cnf
[Inferior 1 (process 21357) exited normally]
(gdb) 
```
## s_server debugging ##

From the top directory call gdb or ddd with arguments:

```
LD_PRELOAD=/lib/x86_64-linux-gnu/libpthread.so.0 gdb --args ./install_dir/bin/openssl  s_server -engine ateccx08 -accept 49917 -Verify 4 -cert certstore/personal/homut_server.crt -key certstore/privkeys/homut_server.key -CApath trusted -CAfile certstore/trusted/homut_bundle.crt
```
## s_client debugging ##

From the top directory call gdb or ddd with arguments:
```
LD_PRELOAD=/lib/x86_64-linux-gnu/libpthread.so.0 gdb --args ./install_dir/bin/openssl s_client -engine ateccx08 -connect localhost:49917 -cert certstore/personal/homut_client.crt -key certstore/privkeys/homut_client.key -showcerts -CApath trusted -CAfile certstore/trusted/homut_bundle.crt

```
Make sure the server is up and running before debugging starting.

## Rand debugging ##

From the top directory call gdb or ddd with arguments:
```
LD_PRELOAD=/lib/x86_64-linux-gnu/libpthread.so.0 gdb --args ./install_dir/bin/openssl  rand -engine ateccx08 -hex 12
```

# To use Linux lcov for visualizing coverage results
* Add options to Makefile CFLAGS (line 63) as follows:
```
--coverage -ox
```
* Run openSSL command as normal.  Note that it will produce 2 output files per module, named with suffixes .gnno, and .gcda  Example as follows:
```
openssl ec -in key.pem -pubout -out pubkey.pem
```
* Run lcov tool, specifying top-level directory where coverage data is to be analyzed.
```
lcov -d . -c -o x.info
```
* Generate HTML report as follows:
```
genhtml -o report x.info
```
* View report
```
firefox report/index.html
```
