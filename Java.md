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
    - *Windows:* 
        1. make sure `/Users/<user>/AppData/Local/Temp/hsperfdata_<user>` is writable for Everyone (Security tab) 
        2. env var `TMP` must be different from `TEMP`, set `TMP` to eg. `c:\tmp`
