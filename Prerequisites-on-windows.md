## Visual Studio 2012

This ships with VC++11 and support for all the C++11 goodness. No plugins or anything are required and you can likely even use an express edition for C++.

## Boost

Installing Boost is pretty easy once you have VS installed. You can actually use the installer from [BoostPro](http://www.boostpro.com/download/) once they have one for Boost 1.52.0. Otherwise, you can build from source by following the directions [here](http://www.boost.org/doc/libs/1_53_0/more/getting_started/windows.html). Just be aware that you don't need all of boost if you want to save some time. When it comes time to run bjam.exe, your command line should look something like this:

```
bjam.exe toolset=msvc link=shared --with-system --with-test
```

You can put the headers and libraries anywhere you like, but you must define two environment variables that Visual Studio will be looking for:

BOOST_INCLUDE = <path to the 'include' sub-directory of the boost distribution>
BOOST_LIB = <path where the boost libraries were built>

## Java (optional)

If you want to build the java bindings, you need to download a JDK >= v1.6. Otherwise just unload the dnp3java project from your solution.

With the JDK installed, define the following environment variable so that visual studio can find the jni headers:

```
JAVA_HOME = <root directory of the jdk installation>
```

On my machine this is something like C:\Program Files (x86)\Java\jdk1.7.0_11