## C++11

The core library written in C++, but makes use of more and more C++11 features all the time. This makes the code faster and easier to understand, but you do need a C++11 compiler. On Linux this means G++ >= 4.6.x (Clang will be tried shortly) and on windows this means Visual Studio 12 (VC++11).

## Boost libraries >= version 1.52.0

The usage of boost has been substantially reduced from the original open source project. The main library only needs Boost::ASIO (header-only) and Boost::System (library). Follow the platforms specific directions to get Boost installed on your system. An asio-like networking api may be available in future releases of the C++ standard at which point the project may drop Boost altogether.

## Platforms besides Windows and Linux

In theory, the library ought to work on MacOS and a host of other platforms supported by BOOST, but no one has tried it yet. Be the first!