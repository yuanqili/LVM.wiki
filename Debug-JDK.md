## GDB

- [GDB dashboard](https://github.com/cyrus-and/gdb-dashboard)

Setup GDB with a better UI

```sh
wget -P ~ https://git.io/.gdbinit
pip install pygments
```

By default, JVM doesn't honor frame pointer, which would cause missing stack trace. Since Java 9, an option is available to enable frame pointer preservation, `-XX:+PreserveFramePointer`.

```sh
gdb --args ./java -XX:+PreserveFramePointer -XX:+PreserveFramePointer hello.java
```
