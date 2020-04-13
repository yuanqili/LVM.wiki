Commit: `448a1d519af3cf9c443302a1dd0dd28c20713333`

Add build framework for Java classes and JNI.

Added build framework for compiling Java code we want to run in OSv (in/with
Java payload), as well as JNI, i.e., OSv-specific C code we want to run from the
above Java code. The Java source files in `java/src` are now all compiled during
build and the result is one JAR, `build/$mode/java/cloudius.jar`
(`/cloudius.jar` in bootfs).

As an example of JNI, I used the not-working-yet balloon feature. The file below
is supposed to have one *native* (implemented in C) function `giveup()`. This
function's implementation is in `java/jni/balloon.c`. We get this file to
compile to `balloon.so` (`/usr/lib/jni` in bootfs).

```cpp
// java/jni/balloon.c, compiled to balloon.so

JNIEXPORT jboolean JNICALL
java_com_cloudius_balloon_Balloon_giveup(JNIENV *env, jobject self, jbyteArray array)
{
    jboolean iscopy = 0;
    jbyte *p = (*env)->GetPrimitiveArrayCritical(env, array, &iscopy);
    if (iscopy)
        return JNI_FALSE;
    
    int len = (*env)->GetArrayLength(env, array);
    fprintf(stderr, "Before page alignment: %x len %d\n", p, len);

    jbyte *newp = (jbyte*) (((unsigned long) p + 4095) & ~4095);
    len = (len - (newp - p)) & ~4095;
    p = newp;
    fprintf(stderr, "After page alignment: %x len %d\n", p, len);

    munmap(p, len);
    (*env)->ReleasePrimitiveArrayCritical(env, array, p, 0);
    return JNI_TRUE;
}
```

```java
// java/src/com/cloudius/balloon/Balloon.java

public class Balloon
{
    static { Config.loadJNI("balloon.so"); }

    private native boolean giveup(byte[] buffer);
    
    // balloonBuffers is a list of objects allocated on the heap and then given
    // up to the system, using giveup(). We need to keep references to these
    // objects, so they won't be freed by the GC (the whole point of the balloon
    // is that they continue to take up space in the heap). Note that these
    // objects *can* move in the heap (and we need to handle this by finding
    // where they move to).
    private var balloonBuffers = new LinkedList<byte[]>();
    
    public void inflate(int size) {
        var buf = new byte[size];
        balloonBuffers.add(buf);
        if (!giveup(buf))
            throw new RuntimeException("Balloon.giveup() failed!");
        System.out.println("inflate(" + size + ") done");
    }

    public static void main(String[] args) {
        Balloon b = new Balloon();
        for (int i = 18; i < 20; i++) {
            int size = 1 << i;
            System.out.println("Trying size " + size);
            b.inflate(size);
            // exercise gc a bit, to cause object movements
            for (int j = 0; j < 1000; j++) {
                System.out.println(j);
                byte[] a = new byte[20000];
            }
            System.gc(); // exercise gc a bit, to cause object movements
        }
        System.out.println("Done.");
    }
}
```

```makefile
jni = java/jni/balloon.so
$(jni): INCLUDES += -I/usr/lib/jvm/java/include -I/usr/lib/jvm/java/include/linux

bootfs.bin: ... $(jni) ...
    $(src)/scripts/mkbootfs.py \
        -o $@ \
        -d $@.d \
        -m $(src)/bootfs.manifest \
        ...
```

```manifest
[manifest]
...
/clodius.jar: java/cloudius.jar
/usr/lib/jni/balloon.so: java/jni/balloon.so
...
```
