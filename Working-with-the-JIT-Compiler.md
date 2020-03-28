## Tiered Compilation

The primary difference between the C1 and C2 compilers is their *aggressiveness* in compiling code. The C1 compiler begins compiling sooner than the C2 compiler does. This means that during the beginning of code execution, the C1 compiler will be faster, because it will have compiled correspondingly more code than the C2 compiler. The engineering tradeoff here is the knowledge the C2 compiler gains while it waits, allowing it to make better optimizations in the compiled code. Ultimately, code produced by the C2 compiler will be faster than that produced by the C1 compiler.

From a user's perspective, the benefit to that tradeoff is based on how long the program will run and how important the startup time of the program is.

In *tiered compilation*, the JVM starts with the C1 compiler and then use the C2 compiler as code gets hotter. It can be explicitly disabled with the `-XX:-TieredCompilation` flag, which we will discuss later.

## Common Compiler Flags

### Tuning the Code Cache

When the JVM compiles code, it holds the set of assembly-language instructions in the code cache. The code cache has a fixed size, and once it has filled up, the JVM is not able to compile any additional code. When the code cache fills up, the JVM spits out this warning:

```
Java HotSpot(TM) 64-Bit Server VM warning:
    CodeCahce is full. Compiler has been disabled.
    Try increasing the code cache size using -XX:ReservedCodeCacheSize=
```

The maximum size of the code cache is set via the `-XX:ReservedCodeCacheSize=N` flag. There is also an initial size specified by `-XX:InitialCodeCacheSize=N`, which is by default 2496KB, and the default maximum is 240MB. Resizing the cache happens in the background and doesn't really affect performance.

In Java 11, the code cache is segmented into three parts: 1) nonmethod code, 2) profiled code, and 3) nonprofiled code. By default, the code cache is sized the same way, up to 240MB, and you can still adjust the total size of the code by using the `ReservedCodeCacheSize` flag. In that case, the nonmethod code segment is allocated space according to the number of compiler threads; on a machien with fource CPUs, it will be about 5.5MB. The other two segments then equally divide the remaining total code cache, i.e., about 117.2MB each on the machine with four CPUs, yielding 240MB total. You'll rarely need to tune these segments individually, but if so, the flags are `XX:NonMethodCodeHeapSize=N`, `XX:ProfiledCodeHeapSize=N`, and `XX:NonProfiledCodeHeapSize`.

### Inspecting the Compilation Process

The `-XX:+PrintCompilation` flag gives us visibility into the workings of the compiler. Every time a method (or loop) is compiled, the JVM prints out a line with information about what has just been compiled. Most lines of the compilation log have the following format:

```
timestamp compilation_id attributes (tiered_level) method_name size deopt
```

The `attributes` field is a series of five characters that indicates the state of the code being compiled. If a particular attribute applies to the given compilation, the character shown in the following list is printed; otherwise, a space is printed for that attribute. Hence the five-character attribute strign may appear as two or more items separated by spaces. The various attributes are as follows:

- `%` the compilation is on-stack replacement (OSR)
- `s` the method is synchronized
- `!` the method has an exception handler
- `b` compilation occurred in blocking mode
- `n` compilation occurred for a wrapper to a native method


In some cases a message at the end of the compilation line will indicate that some sort of deoptimization has occurred; these are typically the phrases `made not entrant` or `made zombie`. We'll discuss them later.

### Tiered Compilation Levels

The compilation log for a program using tiered compilation prints the tier level at which each method is compiled. There are five levels of compilation, because the C1 compiler has three levels.

- 0: interpreted code
- 1: simple C1 compiled code
- 2: limited C1 compiled code
- 3: full C1 compiled code
- 4: C2 compiled code

A typical compilation log shows that most methods are first compiled at level 3: full C1 compilation. (All method sstart at level 0, but of course that doesn't appear in the log.) If a method runs often enough, it will get compiled at level 4, and the level 3 code will be made not entrant.

If the C2 compiler queue is full, methods will be pulled from the C2 queue and compiled at level 2, which is the level at which the C1 compiler uses the invocation and back-edge counters (but doesn't require profile feedback). That gets the method compiled more quickly; the method will later be compiled at level 3 after the C1 compiler has gathered profile information, and finally compiled at level 4 when the C2 compiler queue is less busy.

On the other hand, if the C1 compiler queue is full, a method that is scheduled for compilation at level 3 may become eligible for level 4 compilation while still waiting to be compiled at level 3. In that case, it is quickly compiled to level 2 and then transitioned to level 4.

### Deoptimization

Deoptimization means that the compiler has to *undo* a previous compilation. The effect is that the performance of the application will be reduced—at least until the compiler can recompile the code in question. Deoptimization occurs in two cases: when code is *made not entrant* when code is *made zombie*.

#### Not Entrant Code

Two things cause code to be made not entrant. One is due to the way classes and interfaces work, and one is an implementation detail of tiered compilation.

Suppose we have an interface `StockPriceHistory` with two implementations: a basic one `StockPriceHistoryImpl` and one that adds logging `StockPriceHistoryLogger` to each operation. In the RESTful code, the implementation used is based on the `log` parameter of the URL:

```java
StockPriceHistory sph;
String log = request.getParameter("log");
if (log != null && log.equals("true"))
    sph = new StockPriceHistoryLogger(...);
else
    sph = new StockPriceHistoryImpl(...);
sph.getHighPrice();
sph.getStddev();
```

If a bunch of calls are made to `http://localhost:8080/StockServlet` which caused `StockPriceHistoryImpl` JIT compiled, and later on a call is made to `http://localhost:8080/StockServlet?log=true`, the previous optimizations are no longer valid. This generates a deoptimization trap, and the previous optimizations are discarded. If a log of additional calls are made with logging enabled, the JVM will quickly end up compiling that code and making new optimizations.

The second thing that can cause code to be made not entrant is the way tiered compilation works. When code is compiled by the C2 compiler, the JVM must replace the code already compiled by the C1 compiler. It does this by marking the old code as not entrant and using the same deoptimization mechanism to substitute the newly compiled (and more efficient) code. Hence, when a program is run with tiered compilation, the compilation log will show a slew of methods that are made not entrant. 

#### Deoptimizing Zombine Code

When the compilation log reports that is has made zombie code, it is saying that it has reclaimed previous code that was made not entrant. In the preceding example, after a test was run with the `StockPriceHistoryLogger` implementation, the code for the `StockPriceHistoryImpl` class was made not entrant. But objects for the `StockPriceHistoryImpl` class remained. Eventually, all those objects were reclaimed by GC. When that happened, the compiler noticed that the methods of that class were now eligible to be marked as zombie code.

When zombie methods are identified, the code in question can be removed from the code cache, making room for other classes to be compiled.

## Advanced Compiler Flags

### Compilation Thresholds

The major factor trigger compilation is how often the code is executed; once it is executed a certain number of times, its compilation threshold is reached, and the compiler deems that it has enough information to compile the code. Compilation is based on two counters in the JVM: the number of times the method has been called, and the number of tiems any loops in the method have branched back. *Branchking back* can effectively be thought as the number of times a loop has completed execution, either because it reached the end of the loop itself, or because it executed a branching statement like `continue`.

Tunings affect these thresholds. When tiered compilation is *disabled*, standard compilation is triggered by the value of the `-XX:CompileThreshold=N` flag, which by default value if 10,000. Changing the value of the `CompileThreshold` flag will cause the compiler to choose to compile the code sooner than it normally would have.

But this flag only works when tiered compilation is disabled, when means that when tiered compilation is enabled (as it normally is), this flag does nothing at all. Use of this flag is really just a holdover from JDK 7 and earlier days. This flag used to be recommended for two reasons: first, lowering it would improve startup time for an application using the C2 compiler, since code would get compiled more quickly; second, it could cause some methdos to get compiled that otherwise never would have been compiled.

Practically speaking, this means that the counters are a relative measure of the *recent* hotness of the method or loop. One side effect is that somewhat frequently executed code may never be compile by the C2 compiler, even for programs that run forever. These methods are sometimes called *luckwarm* as opposed to hot. Before tiered compilation, this was one case where reducing the compilation threshold was beneficial.

Today, however, even the lukewarm methods will be compiled, though perhaps they could be ever-so-slightly improved if we could get them compiled by the C2 compiler rather than the C1 compiler. Little practical benefit exists. You can try tune these parameters by `-XX:Tier3InvocationThrehold=N` (default 200) and `-XX:Tier4InvocationThreshold=N` (default 5000). Similar flags are available for the back-edge threshold.

### Compilation Threads

When a method (or loop) becomes eligible for compilation, it is queued for compilation. The queue is processed by one or more background threads. These queues are not strictly FIFO; methods whose invocation counters are higher have priority. So even when a program starts execution and has lots of code to compile, this priority ordering helps ensure that the most important code will be compiled first. This is another reason the compilation ID in the `PrintCompilation` output can out of order.

The C1 and C2 compilers have different queues, each of which is processed by (potentially multiple) different threads. The number of threads is based on a complex formula of logarithms.

| CPUs | C1 threads | C2 threads |
|------|------------|------------|
|   1 | 1 |  1 |
|   2 | 1 |  1 |
|   4 | 1 |  2 |
|   8 | 1 |  2 |
|  16 | 2 |  6 |
|  32 | 3 |  7 |
|  64 | 4 |  8 |
| 128 | 4 | 10 |

The number of compiler threads can be adjusted by setting the `-XX:CICompilerCount=N` flag. When might you consider adjusting this value? Because the default value is based on the number of CPUs, this is one case where running with an older version of JDK 8 inside a Docker container can cause the automatic tuning go awry. Similarly, if a program is run on a single-CPU virtual machine, having only one compiler thread might be slightly beneficial: limited CPU is available, and having fewer threads contneding for that resource will help performance in many circumstances. However, that advantage is limited only to the initial warm-up period; after that, the number of eligible methods to be compiled won't really cause contention for the CPU.

One other setting is `-XX:BackgroundCompilation` flag, which by default is `true`, which means that the queue is processed asynchronously as just described. If it is set to `false`, when a method is eligible for compilation, code that wants to execute it will wait until it is in fact compiled (rather than continuing to execute in the interpreter). Background compilation is also disabled when `-Xbatch` is specified.

### Inlining

The basic decision about whether to inline a method depends on how hot it is and its size. The JVM determines if a method is hot based on an internal calculation. If a method is eligible for inling because it is called frequently (i.e., hot), it will be inlined only if its bytecode size is less than 325 bytes (or whatever is specified as the `-XX:MaxFreqInlineSize=N` flag). Otherwise, it is eligible for inlining only if it is smaller than 35 bytes (or whatever is specified as the `-XX:MaxInlineSize=N` flag).

Blindly increse `MaxInlineSize` will cause a large (in size) method being inlined even for the first invocation. However, if it is called frequently, it will eventually be inlined, assuming its size is less than 325 bytes. Otherwise, the net effect of tuning the `MaxInlineSize` flag is that it might reduce the warmup time needed for a test, but it is unlikely that it will have a big impact on a long-running application.

Tuning the inlining flags is rarely needed, and recommendations to do so often fail to account for the relationship between normal inlining and frequent inlining. Make sure to account for both cases when investigating the effects of inlining.

### Escape Analysis

The C2 compiler performs aggressive optimizations if escape analysis is enabled (`-XX:+DoEscapeAnalysis`, `true` by default). For example, consider this class to work with factorials:

```java
public class Factorial {
    private BigInteger factorial;
    private int n;
    public Factorial(int n) {
        this.n = n;
    }
    public synchronized BigInteger getFactorial() {
        if (factorial == null)
            factorial = ...;
        return factorial;
    }
}
```

To store the first 100 factorial values in an array, this code would be used:

```java
ArrayList<BigInteger> list = new ArrayList<BigInteger>();
for (int i = 0; i < 100; i++) {
    Factorial factorial = new Factorial(i);
    list.add(factorial.getFactorial());
}
```

Here, the `factorial` object is referenced only inside that loop; no other code can ever access that object. Hence, the JVM is free to perform optimizations on that object:

- It needn't get a synchronization lock when calling the `getFactorial()` method.
- It needn't store the field `n` in memory; it can keep that value in a register. Similarly, it can store the `factorail` object reference in a register.
- In fact, it needn't allocate an actual factorial object at all; it can just keep track of the individual fields of the object.

The example is simple, but such optimizations are possible even with more-complex code. Depending on the code usage, not all optimizations will necessarily apply. But escape analysis can determine which of these optimizations are possible and make the necessary chagnes in the compiled code.

## Precompilation

### Ahead-of-Time (AOT) Compilation

AOT compilation allows you to compile some (or all) of your application in advance of running it. The compiled code becomes a shared libary that the JVM uses when startign the application. In theory, this means the JIT needn't be involved, at least in the startup of your application: your code should initially run at least as well as the C1 compiled code without having to wait for that code to be compiled.

In practice, it's a *little* different: the startup time of the appliaction is greatly affected by the size of the shared library (and hence the time to load that shared library into the JVM). That means a simple application like a hello world won't run any faster when you use AOT (in fact, it may run even slower depending on the choices made to precompile the shared library). AOT compilation is targetd toward something like a REST server that has a relatively long startup time. That way, the time to load the shared library is offset by the long start up time, and AOT produces a benefit.

```sh
$ jaotc --compile-commands=/tmp/methods.txt \
        --output JavaBaseFilteredMethods.so \
        --compile-for-tiered \
        --module java.base
```

The time to load the shared library depends on its size, which is a factor of the number of methods in the library. You can load multiple shared libraries that pre-compile different parts of code as well, which may be easier to manage but has the same performance, so we'll concentrate on a single library.

While you might be tempted to precompile everything, you'll obtain better performance if you judiciously precompile only subsets of the code. That's why this recommendation is to compile only the `java.base` module.

The compile commands in the `/tmp/methods.txt` file in this example also serve to limit the data that is compiled into the shared library. That file contains lines that look like this:

```
compileOnly java.net.URI.getHost()Ljava/lang/String;
```

This line tells `jatoc` that when it compiles the `java.net.URI` class, it should include only the `getHost()` method. We can have other lines referencing other methods from that class to include their compilation as well; in the end, only the methods listed in the file will be included in the shared library.

Once the library has been created, you use it with your application like this:

```sh
$ java -XX:AOTLibrary=/path/to/JavaBaseFilteredMethods.so <other args>
```

If you want to make sure that the library is being used, include the `-XX:+PrintAOT` flag in your JVM arguments.

### GraalVM Native Compilation

AOT compilation was beneficial for relatively large programs but didn't help (and could hinder) small quick-running programs. That is because its architecture has the JVM load and shared library. The GraalVM can produce full native executables that run without the JVM. These executables are ideal for short-lived programs. The GraalVM produces binaries that start up qute fast, particularly when comparing them to the running programs in the JVM. However, in this mode the GraalVM does not optimize code as aggressively as the C2 compiler, so given a sufficiently long-running application, the traditional JVM will win out in the end.

Limitations also exist on which Java features can be used in a program compiled into native code. These limitations include the following:

- dynamic class loading (e.g., by calling `Class.forName()`)
- finalizers
- the Java Security Manager
- JMX and JVMTI (including JVMTI profiling)
- use of reflection often requires special coding or configuration
- use of dynamic proxies often requires special configuration
- use of JNI requires special coding or configuration
