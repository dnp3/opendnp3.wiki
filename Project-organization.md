### The main directories in the root of the project are organized by language:

```haskell
/cpp                     // root for all c++ source code
  /src/opendnp3          // the core library
  /tests                 // tests of the core library (boost::unit_test_framework)
  /demos                 // simple master and outstation example projects
/java                    // root for Java bindings
  /cpp                   // where JNI bindings and adapters live
  /maven                 // java source code root
    /api                 // java-doced api in pure java
    /bindings            // classes with native methods and adapter code
/clr                     // Microsoft .NET wrappers

```