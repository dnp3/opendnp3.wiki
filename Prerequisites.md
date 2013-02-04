## C++11

The core library written in C++, but makes use of more and more C++11 features all the time. This makes the code faster and easier to understand, but you do need a C++11 compiler.

## Boost libraries >= version 1.52.0

The usage of boost has been substantially reduced from the original open source project. The main library only needs Boost::ASIO (header-only) and Boost::System (library). Follow the platforms specific directions to get Boost installed on your system. An asio-like networking api may be available in future releases of the C++ standard at which point the project may drop Boost altogether.

## Platforms besides Windows and Linux

In theory, the library should work on MacOS and a host of other platforms supported by BOOST, but no one has tried it yet. Be the first!

## Java (optional)

If you want to build the java bindings shared library you need at least JDK 1.6. For either build system to find the jni headers you need to define the JAVA_HOME environment variable:

```
JAVA_HOME = <root directory of the jdk installation>
```

On windows this might be something like:

`C:\Program Files (x86)\Java\jdk1.7.0_11`

On linux this might be something like: 

`/usr/lib/jvm/java-7-oracle`
