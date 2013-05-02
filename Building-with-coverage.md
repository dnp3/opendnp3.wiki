```
./configure CXXFLAGS=-g --with-lcov
```

64-bit platforms currently have a bug that keeps lcov from working properly with shared library compilation (fpic). SO:

```
./configure CXXFLAGS=-g --with-lcov --disable-shared
```

the console output should show a line near the bottom: configure: --with-lcov=yes

```
make clean
make
make check
```

now generate the info file with lcov
```
lcov -c -d ./ -b ./ -o coverage.info
```

and then the html versions:
```
genhtml coverage.info -o test_html
```