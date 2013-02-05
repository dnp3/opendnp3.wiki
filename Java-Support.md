Java support is accomplished via a technology called Java Native Interface (JNI). You don't really need to know anything about JNI to use the library from Java, but it is good to understand a little about what's going on so you can properly build and deploy it.

There are two components to the java bindings. The java part will look and feel just like the Java that you're used to. It's built, deployed, and retrieved by Maven. In fact, you can get the libraries from oss.sonatype.org directly in your build system by describing the maven artifact in your pom or IDE:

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