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