Micro-controllers were not a target during the early development of OpenDNP3. The library was originally developed for a specific purpose in 2006 to target this [embedded Linux platform](http://www.embeddedarm.com/products/board-detail.php?product=TS-7250). Early on, the developers were very careful to isolate platform specific issues and eventually these specifics were migrated to use the Boost C++ libraries as a means of maintaining platform independence.

Now the library runs on more platforms with an operating system than any other implementation. This platform independence can be primarily attributed to the excellent [ASIO](http://think-async.com/) library.

