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

1.4 Add zyre dependency:

```
brew install zyre
```