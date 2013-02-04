The build process on Linux should be very familiar. To start either clone the git repository or download an unpack a tarball from the landing page.

The default prefix is set for Ubuntu (/usr) so you may need to adjust this for another Linux distribution so that headers and libraries get sent to the right place.

To build the libraries and install them + the headers:

```
$ autoreconf -i -f 
$ ./configure
$ make -j <parallelism, 1.5x times number of cores/cpus>
$ sudo make install
```

If you want to run the unit tests, you can type

```
$ make check
```

This will produce and run an executable called dnp3test that uses boost::unit_test_framework command line arguments. Extensive documentation on this can be found [here](http://www.boost.org/doc/libs/1_53_0/libs/test/doc/html/index.html), but a good default invocation so that you can see a progress bar is:

```
dnp3test --show_progress
```
