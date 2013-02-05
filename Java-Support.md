Java support is accomplished via a technology called Java Native Interface (JNI). You don't really need to know anything about JNI to use the library from Java, but it is good to understand a little about what's going on so you can properly build and deploy it.

There are two components to the java bindings. The java part will look and feel just like the Java that you're used to. It's built, deployed, and retrieved by Maven. In fact, you can have your build system or IDE retrieve the libraries from oss.sonatype.org directly:

```xml
 <dependencies>
        <dependency>
            <groupId>com.automatak.dnp3</groupId>
            <artifactId>opendnp3-bindings</artifactId>
            <version>1.1.0-SNAPSHOT</version>
            <scope>compile</scope>
        </dependency>
</dependencies>
```

The second part of the bindings is a native shared library that implements some of the functions marked 'native' in the java source code. Think of it like an interface that the cpp code has to meet. You really never want to have to learn this technology. It works, it performs, but it's not fun to write. At run-time, a static initializer is called to load the library before any of the native methods can be called.

```java
static {
  if(System.getProperty("com.automatak.dnp3.nostaticload") == null)
  {
    System.loadLibrary("opendnp3java");
  }
}
```

Notice that there's a property that you can set to suppress the static loading.  This is important for OSGi containers as you'll need to load the library on the right class-loader. If you don't know what OSGi is don't worry about how and when the library gets loaded, just make sure you have the right shared library built and installed. 
