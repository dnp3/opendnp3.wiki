### The main directories are organized by language:

```java
/cpp                     // root for all c++ source code
  /include/opendnp3      // public headers
  /src/opendnp3          // private part of the core library and implementation
  /tests                 // tests of the core library
  /demos                 // simple master and outstation example projects
/java                    // root for Java bindings
  /cpp                   // where JNI bindings and adapters live
  /api                   // java-doced api in pure java
  /bindings              // classes with native methods and adapter code
  /example               // java master / outstation examples
/clr                     // Microsoft .NET wrappers

```

### Minor directories:
```java
/config                  // visual studio property sheets mostly
/scripts                 // install scripts for Boost if you MUST
/m4                      // autotools macros
/profile                 // device profile documents (not up-to-date)
```
