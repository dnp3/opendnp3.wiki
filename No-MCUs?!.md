Micro-controllers (MCUs) were not a target during the early development of OpenDNP3. The library was originally developed for a specific purpose in 2006 to target this [embedded Linux platform](http://www.embeddedarm.com/products/board-detail.php?product=TS-7250). The portability of the codebase can be primarily attributed to the excellent [ASIO](http://think-async.com/) library.

The market is saturated with implementations designed to run on MCUs.  The fact is, however, that implementations written in C for an MCU don't necessarily scale very well on servers. Asynchronous I/O and C++ are far appropriate choices for server platforms.

