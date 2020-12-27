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

Right now, there are four main entry points:

1. Writing or generating WebAssembly directly at the assembly level.
2. Porting a C/C++ application with Emscripten.
3. Writing a Rust application and targeting WebAssembly as its output.
4. Using AssemblyScript which looks similar to TypeScript and compiles to WebAssembly binary.

## Wat

TBD

## Emscripten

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

## AssemblyScript

https://assemblyscript.org

TDB

## WebAssembly JavaScript API

The JavaScript API provides developers with the ability to create modules, memories, tables, and instances. 

Given a WebAssembly instance, JavaScript code can synchronously call its exports, which are exposed as normal JavaScript functions. 

Arbitrary JavaScript functions can also be synchronously called by WebAssembly code by passing in those JavaScript functions as the imports to a WebAssembly instance. 

JavaScript developers could even think of WebAssembly as just a JavaScript feature for efficiently generating high-performance functions.

The [WebAssembly](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/WebAssembly) JavaScript object acts as the namespace for all WebAssembly-related functionality:

- Loading WebAssembly code, using the `WebAssembly.instantiate()` function.
- Creating new memory and table instances via the `WebAssembly.Memory()`/`WebAssembly.Table()` constructors.
- Providing facilities to handle errors that occur in WebAssembly.

### Exported WebAssembly functions

Exported WebAssembly functions are how WebAssembly functions are represented in JavaScript.

Exported WebAssembly functions are basically just JavaScript wrappers that represent WebAssembly functions in JavaScript.

You can retrieve exported WebAssembly functions by accessing a function exported from a wasm module instance via `Instance.exports`.

- Their `length` property is the number of declared arguments in the wasm function signature.
- Their `name` property is the `toString()` result of the function's index in the wasm module.

```wat
(module
  (func $i (import "imports" "imported_func") (param i32))
  (func (export "exported_func")
    i32.const 42
    call $i)) 
```

```js
var importObject = { imports: { imported_func: arg => console.log(arg) } };

WebAssembly.instantiateStreaming(fetch('simple.wasm'), importObject)
  .then(obj => obj.instance.exports.exported_func())
  .catch(ex => console.error('Wasm Error', ex));
```

### Memory

The memory accessible by a particular WebAssembly Instance is confined to one specific — potentially very small — range contained by a WebAssembly Memory object. 

This allows a single web app to use multiple independent libraries — each of which are using WebAssembly internally — to have separate memories that are fully isolated from each other.

The unit is WebAssembly pages — these are fixed to 64KB in size.

```js
// instance has an initial size of 640KB, 
// and a maximum size of 6.4MB
var memory = new WebAssembly.Memory({initial:10, maximum:100});

WebAssembly.instantiateStreaming(fetch('memory.wasm'), {js: {mem: memory}})
...
```

WebAssembly memory exposes its bytes by providing a buffer getter/setter that returns an `ArrayBuffer`:

```js
// to write 42 directly into the first word of linear memory
new Uint32Array(memory.buffer)[0] = 42;

// retrieve the same value
new Uint32Array(memory.buffer)[0]
```

### Tables

A WebAssembly Table is a resizable typed array of references that can be accessed by both JavaScript and WebAssembly code.

```wat
(module
  (func $thirteen (result i32) (i32.const 13))
  (func $fourtytwo (result i32) (i32.const 42))
  (table (export "tbl") anyfunc (elem $thirteen $fourtytwo))
)
```

```js
WebAssembly.instantiateStreaming(fetch('table.wasm'))
  .then(obj => {
	// access the data in the tables
	var tbl = obj.instance.exports.tbl;
	console.log(tbl.get(0)());  // 13
	console.log(tbl.get(1)());  // 42
  });
```

### Globals

WebAssembly has the ability to create global variable instances, accessible from both JavaScript and importable/exportable across one or more `WebAssembly.Module` instances.

```wat
(module
   (global $g (import "js" "global") (mut i32))
   (func (export "getGlobal") (result i32)
        (global.get $g))
   (func (export "incGlobal")
        (global.set $g
            (i32.add (global.get $g) (i32.const 1))))
)
```

```js
const global = new WebAssembly.Global({value:'i32', mutable:true}, 13);

WebAssembly.instantiateStreaming(fetch('global.wasm'), { js: { global } })
.then(({instance}) => {
    instance.exports.getGlobal();  	// 0
    global.value = 42;
    instance.exports.getGlobal()  	// 42
    instance.exports.incGlobal();
    global.value 					// 43
});
```

## Node.js

TBD

## WASI

TBD

## References

- https://webassembly.org
- https://developer.mozilla.org/en-US/docs/WebAssembly 
- [WebAssembly specification](https://webassembly.github.io/spec/core/)
- [WebAssembly JavaScript API](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/WebAssembly)
- https://github.com/mdn/webassembly-examples
- [wasmtime: A standalone runtime for WebAssembly](https://github.com/bytecodealliance/wasmtime)
- [WASI: A system interface to run WebAssembly outside the web](https://hacks.mozilla.org/2019/03/standardizing-wasi-a-webassembly-system-interface/)
- http://asmjs.org
- https://emscripten.org
- https://www.assemblyscript.org
- [WasmFiddle](https://wasdk.github.io/WasmFiddle/)
- [WebAssembly Explorer](https://mbebenita.github.io/WasmExplorer/)