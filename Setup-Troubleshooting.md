# 1. meson dependencies

Dependency libzmq found: NO

## 1.2 libczmq dependencies

autoconf and automake 

## 1.3 autoconf and automake setup

### 1.3.1 Attempt 1

 - https://superuser.com/questions/383580/how-to-install-autoconf-automake-and-related-tools-on-mac-os-x-from-source

Make sure to install also the libtools: OS X does variant does not include libtoolize, which is requried by `autogen.sh`. 

More errors show up:

```bash
zbeacon.c:278:5: error: implicit declaration of function 'zsocket_set_rcvtimeo' is invalid in C99 [-Werror,-Wimplicit-function-declaration]
    zsocket_set_rcvtimeo (zbeacon_socket (client_beacon), 500);
```

Gave up this route.

### 1.3.2 Attempt 2:

http://macappstore.org/czmq/

Install homebrew and then do:

```
brew install czmq
```
Seems to address the dependency.

## 1.3 Has header "zmq.hpp":

Solves it:

https://github.com/scanse/sweep-sdk/issues/113

```
 think brew does not ship the C++ bindings for ZeroMQ, only the low-level C library. If you want to check out the pub-sub example with ZeroMQ and Protobuf you have to install the C++ wrapper header yourself:

https://github.com/zeromq/cppzmq/blob/master/zmq.hpp
http://zeromq.org/topics:cppzmq
It may suffice to copy it to /usr/local/include/ or add it to the compiler include search path.
```

## 1.4 Add zyre dependency:

```
brew install zyre
```

## 1.5 sqlite3_enable_load_extension

```
Checking for function "sqlite3_enable_load_extension": NO

Meson encountered an error in file meson.build, line 73, column 4:
Subproject directory '3rd/sqlite3' does not exist and cannot be downloaded:
No sqlite3.wrap found for '3rd/sqlite3'
```

Apparently sqlite3 ships by default without allowing this function to be used, which in turn is needed in this project. No solution yet, some pointers:

 - https://stackoverflow.com/questions/28483072/sqlite3-cant-loading-extension
 - https://www.sqlite.org/cintro.html

 - Default location for old sqlite3 is `/usr/local/bin`. The function sought should be located in the C API, which is available via the include folder `/usr/local/include`, but appears to be missing on the default installation.
 - Attempting to use the brew sqlite3 refuses to replace the old one, and is placed instead at `/usr/local/opt/sqlite`. (currently being overwritten at ~/.bash_profile
 - sqlite3.h located at `/usr/include`. Still unsure why the function error by maven, as the functions shows on line 5798 of the indicated file:

```
** CAPI3REF: Enable Or Disable Extension Loading
** METHOD: sqlite3
**
** ^So as not to open security holes in older applications that are
** unprepared to deal with [extension loading], and as a means of disabling
** [extension loading] while evaluating user-entered SQL, the following API
** is provided to turn the [sqlite3_load_extension()] mechanism on and off.
**
** ^Extension loading is off by default.
** ^Call the sqlite3_enable_load_extension() routine with onoff==1
** to turn extension loading on and call it with onoff==0 to turn
** it back off again.
**
** ^This interface enables or disables both the C-API
** [sqlite3_load_extension()] and the SQL function [load_extension()].
** ^(Use [sqlite3_db_config](db,[SQLITE_DBCONFIG_ENABLE_LOAD_EXTENSION],..)
** to enable or disable only the C-API.)^
**
** <b>Security warning:</b> It is recommended that extension loading
** be disabled using the [SQLITE_DBCONFIG_ENABLE_LOAD_EXTENSION] method
** rather than this interface, so the [load_extension()] SQL function
** remains disabled. This will prevent SQL injections from giving attackers
** access to extension loading capabilities.
*/
SQLITE_API int sqlite3_enable_load_extension(sqlite3 *db, int onoff);
```

Perhaps path?