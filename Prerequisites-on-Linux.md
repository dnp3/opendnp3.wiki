## g++ >= 4.6.x

The reason the compiler support required is so cutting edge is because of C++11. This was done primarily to reduce the required pieces of Boost. Installation may vary from platform to platform.

**Ubuntu 12.04**
```
$ sudo apt-get install g++-4.6
```

## GNU autotools

Most developers already have this installed, but here are some platform specific hints.

**Ubuntu 12.04**
```
$ sudo apt-get install autotools-dev
```

## Boost
Linux distros (Ubuntu 12.04) haven't caught up to boost 1.52.0 yet. You need to build from source but its pretty easy:

```
$ wget http://sourceforge.net/projects/boost/files/boost/1.52.0/boost_1_52_0.tar.gz/download -O boost.tar.gz
$ tar -xf boost.tar.gz
$ cd boost
$ ./booststrap
$ ./bjam toolset=g++ --with-system --with-test
$ sudo bjam install
```