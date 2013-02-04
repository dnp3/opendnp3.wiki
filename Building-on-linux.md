The build process on Linux should be very familiar. To start either clone the git repository or download an unpack a tarball from the landing page.

The default prefix is set for Ubuntu (/usr) so you may need to adjust this for another Linux distribution so that headers and libraries get sent to the right place.

To build the libraries and install them + the headers:

```
$ autoreconf -i -f 
$ ./configure
$ make -j <parallelism, 1.5x times number of cores/cpus>
$ sudo make install
```



