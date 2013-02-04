The build process on Linux should be very familiar. To start either clone the git repository or download an unpack a tarball from the landing page.

Once you're in the main source directory:

basic build and install

```
$ autoreconf -i -f 
$ ./configure
$ make -j <parallelism, 1.5x times number of cores/cpus>
$ sudo make install
```




