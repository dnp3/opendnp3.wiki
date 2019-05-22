1) Update version numbers in CMake

2) Run the maven release plugin to update the versions in POMs and create the tags

```
cd java
mvn release:prepare
```