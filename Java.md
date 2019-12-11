- `java -XX:+PrintFlagsFinal` prints all the flags available 
- `jinfo -flag <flag> <pid>` shows actual value of the flag for the process
- `jps` prints all java running processes

## Java Memory
- Every thread has its own **stack**.
- Stack stores only primitives.
- Complex objects are stored on the **heap**.
- There is only one heap shared across all threads.
- Pointers to objects in the heap are stored on the stack.
- Primitives are passed to a method as a copy, objects as a reference.
- `-Xmx4g` or `-XX:MaxHeapSize=4g` sets the maximum heap size capacity
- `-Xms6m` or `-XX:InitialHeapSize=6m` sets the initial heap size capacity
- **Metaspace** contains general metadata and serves as a stack for static variables.

### Garbage Collection
Any objects which is not reachable through a reference from the stack is eligible for garbage collection.
- Java Troubleshooting Tool: https://visualvm.github.io 

#### Memory leaks
- **Soft Leak** - no longer needed objects remains referenced
- **Heap Dump** - file containing info about the heap at any moment of time
    - `-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=path/to/file`
    - Java heap analyzer: Memory Analyzer (MAT) https://www.eclipse.org/mat

## Just In Time compilation (JIT)
JVM compiles snippets of frequently run byte code into native code.
- code runs faster the longer it is left to run
- doesn't stop running (while compiled, JVM uses the interpreted version)
- `-XX:+PrintCompilation` prints information about JIT compilation

JIT uses two different compilers for different levels (1-4)
- **C1** compiler does first three levels of compilation
- **C2** compiler does the fourth level of compilation (most frequent runs, the best performance)
- `-XX:+UnlockDiagnosticVMOptions -XX:+LogCompilation` creates a log file about compilation

Code cache is used by JIT
- `XX:+PrintCodeCache`prints information about the code cache
- Code cache can be changed by:
    - `XX:InitialCodeCacheSize`
    - `XX:ReservedCodeCacheSize`
    - `XX:CodeCacheExpansionSize`
- Could be monitored by `jconsole`: Memory > Memory Pool "Code Cache"
    - Uses extra cache for the communication JVM<->jconsole
    - *Windows:* 
        1. make sure `/Users/<user>/AppData/Local/Temp/hsperfdata_<user>` is writable for Everyone (Security tab) 
        2. env var `TMP` must be different from `TEMP`, set `TMP` to eg. `c:\tmp`

JVM 64bit can run with either client and server compiler.
- Use the `-client` compiler for short-time apps with a quick startup 
    - avoids overheads of JIT compilation
    - only if heap < 3GB
- Use the `-server` compiler for long-live apps
    - might be faster with `long` and `double`
    - necessary for heap > 4GB
