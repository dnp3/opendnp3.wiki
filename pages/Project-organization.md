### The main directories in the root of the project are organized by language:

```java
/cpp                     // root for all c++ source code
  /src/opendnp3          // the core library
  /tests                 // tests of the core library
  /demos                 // simple master and outstation example projects
/java                    // root for Java bindings
  /cpp                   // where JNI bindings and adapters live
  /maven                 // java source code root
    /api                 // java-doced api in pure java
    /bindings            // classes with native methods and adapter code
/clr                     // Microsoft .NET wrappers

```

### Here's what the minor directories are for
```java
/config                  // visual studio property sheets, and various other config items
/scripts                 // install scripts for boost if you MUST do this manually
/m4                      // autotools macros
/profile                 // stuff to generate device profile documents (not up-to-date)
```
