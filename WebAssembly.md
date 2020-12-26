WebAssembly (abbreviated Wasm) is a binary instruction format for a stack-based virtual machine. Wasm is designed as a portable target for compilation of high-level languages like C/C++/Rust, enabling deployment on the web for client and server applications.

 WebAssembly is not primarily intended to be written by hand, rather it is designed to be an effective compilation target for source languages.

 WebAssembly modules can be imported into a web (or Node.js) app, exposing WebAssembly functions for use via JavaScript. 

 - fast, efficient, and portable,
   - can be executed at near-native speed across different platforms;
 - readable and debuggable,
   - low-level assembly language with a human-readable text format;
 - secure,
   - runs in a safe, sandboxed execution environment;
 - web friendly,
   - plays nicely with other web technologies.

 **asm.js** is a research project at Mozilla that aims to formally define the subset of JavaScript that compilers like Emscripten and Mandreel already generate (typed arrays as memory, etc.)

## Write WebAssembly

Right now, there are four main entry points:

1. Porting a C/C++ application with Emscripten.
2. Writing or generating WebAssembly directly at the assembly level.
3. Writing a Rust application and targeting WebAssembly as its output.
4. Using AssemblyScript which looks similar to TypeScript and compiles to WebAssembly binary.

 ### Emscripten

 https://emscripten.org

Emscripten is a complete Open Source compiler toolchain to WebAssembly.

 C/C++ ⇒ LLVM ⇒ Emscripten ⇒ Wasm + HTML with JS glue 

```c
/* helloworld.c */

#include <stdio.h>

int main() {
  printf("hello, world!\n");
  return 0;
}
```

```sh
## Compile to JS and Wasm
# WebAssembly is emitted by default, without the need for any special flags.

# emcc is installed on the PATH
emcc helloworld.c -o helloworld.js

# via Docker 
docker run --rm -v $(pwd):/src -u $(id -u):$(id -g) \
  emscripten/emsdk emcc helloworld.c -o helloworld.js

# run with Node
node helloworld.js 

## Generate HTML with embedded JS
./emcc tests/helloworld.c -o helloworld.html

# open in the browser
firefox http://localhost/helloworld.html 

## Compile optimized code
# https://emscripten.org/docs/tools_reference/emcc.html#emcc-o1
emcc -O1 helloworld.c -o helloworld.js 	
```

### AssemblyScript

https://assemblyscript.org

TDB

## WebAssembly JavaScript API

The JavaScript API provides developers with the ability to create modules, memories, tables, and instances. 

Given a WebAssembly instance, JavaScript code can synchronously call its exports, which are exposed as normal JavaScript functions. 

Arbitrary JavaScript functions can also be synchronously called by WebAssembly code by passing in those JavaScript functions as the imports to a WebAssembly instance. 

JavaScript developers could even think of WebAssembly as just a JavaScript feature for efficiently generating high-performance functions.

## References

- https://webassembly.org
- https://developer.mozilla.org/en-US/docs/WebAssembly 
- [WebAssembly specification](https://webassembly.github.io/spec/core/)
- [WebAssembly JavaScript API](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/WebAssembly)
- [wasmtime: A standalone runtime for WebAssembly](https://github.com/bytecodealliance/wasmtime)
- [WASI: A system interface to run WebAssembly outside the web](https://hacks.mozilla.org/2019/03/standardizing-wasi-a-webassembly-system-interface/)
- http://asmjs.org
- https://emscripten.org
- https://www.assemblyscript.org
- [WasmFiddle](https://wasdk.github.io/WasmFiddle/)
- [WebAssembly Explorer](https://mbebenita.github.io/WasmExplorer/)