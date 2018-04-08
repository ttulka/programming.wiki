Node.js imagines JavaScript as a systems language. As a systems language, JavaScript can manipulate memory buffers, processes and streams, and files and sockets.

- Command-line tools (in shell script style) - `$ node` or `$node script.js`
- Process control functions to oversee child processes.
- Buffer object to deal with binary data.
- TCP or UDP sockets with comprehensive event-driven callbacks.
- DNS lookup.
- HTTP and HTTPS client/server.
- Filesystem access.
- Built-in rudimentary unit testing support through assertions.

- No DOM, nor any other browser capability.

## Architecture
- **Asynchronous event-driven** model (via `EventEmitter`) - **non-blocking**.
- **A single execution thread** (less overhead than thread-based architectures - no waiting on I/O or context switching).
- **Callbacks**-based simpler concurrency model.

```
$ node
> var myEmitter = new events.EventEmitter();
> myEmitter.on('myevent', (data) => console.log('myevent received: ' + data))
> myEmitter.emit('myevent', "my data")
myevent received: my data
```

Global object `process` holds information about the environment:
- `process.argv[N]` - program arguments.
- `process.env.ENV_VAR` - environment variables.

## Core Modules
Core modules are a part of Node.js and doesn't have to be declared as a dependency.

`assert`, `buffer`, `c/c++_addons`, `child_process`, `cluster`, `console`, `crypto`, `deprecated_apis`, `dns`, `domain`, `Events`, `fs`, `http`, `https`, `module`, `net`, `os`, `path`, `punycode`, `querystring`, `readline`, `repl`, `stream`, `string_decoder`

### Filesystem I/O
```javascript
const fs = require('fs');
```

All the methods have an *async* and *sync* variant. 

```javascript
fs.readFile('/tmp/hello.txt', { encoding: 'utf8' }, (err, content) => {
  if(err) return console.error(err);
  console.log(content);
});
try {
  let binaryContent = fs.readFileSync('binary.dat');
  console.log(binaryContent.toString('hex'));
} catch(err) {
  console.error(err);
}
```

```javascript
fs.writeFile('/tmp/hello.txt', 'Hello world!', function(err) {
  if(err) return console.error(err);
  // Successfully wrote to the file!
});

var buffer = new Buffer([ 0x48, 0x65, 0x6c, 0x6c, 0x6f ]);
try {
  fs.writeFileSync('binary.txt', buffer);
} catch(err) {
  console.error(err);
}
```
   
#### Relative Paths
`__dirname` and `__filename`

#### Listing Directory Contents
```javascript
fs.readdir('/usr/local/bin', (err, files) => {
  if(err) return console.error(err);
  console.log(files.join(' '));
}
```

#### Streaming Files
```javascript
var readable = fs.createReadStream(__dirname + '/node.txt', { encoding: 'utf8', highWaterMark: 16 * 1024 });
var writable = fs.createWriteStream(__dirname + '/nodeCopy.txt');

readable.once('error', (err) => console.error(err));
readable.once('end', () => console.log("EOF reached."));
readable.on('data', (chunk) => writable.write(chunk));
```

#### Piping Streams
```javascript
var readable = fs.createReadStream(__dirname + '/node.txt', { encoding: 'utf8', highWaterMark: 16 * 1024 });
var writable = fs.createWriteStream(__dirname + '/nodePipe.txt');
// use pipe to copy readable to writable
readable.pipe(writable);
```

### Exporting and Consuming Modules
A **module** encapsulates related code into a single unit of code.

Node provides the `module.exports` interface to expose functions and variables to other files.

- Every module injected only once.
- Modules can be required without using relative paths by putting them in `node_modules`.

```javascript
// export only one object
module.exports = function(subject) {
  console.log('Hello ' + subject);
};
// load it
var hw = require('./hello-world.js');
hw('World!');

// the function definition is done separately then added 
function hello(subject) {
  console.log('Hello ' + subject);
}
module.exports = {
  hello: hello
};
// load it
var hw = require('./hello-world.js');
hw.hello('World!');

// the function definition are directly put
module.exports = {
  hello: function(subject) {
    console.log('Hello ' + subject);
  }
};
// load it
var hw = require('./hello-world.js');
hw.hello('World!');

// the function definition is directly declared
exports.hello = function(subject) {   // exports is a short version of module.exports
  console.log('Hello ' + subject);
};
// load it
var hw = require('./hello-world.js');
hw.hello('World!');
```

#### Exporting with ES6 syntax
```javascript
export function printHelloWorld() {
  console.log("Hello World!");
}
```

## Node Package Manager (npm)
- Online repositories for Node.js packages/modules.
- Command line utility to install Node.js packages.

### Behind a Proxy Server
```
npm config set proxy http://<username>:<password>@<proxy-server-url>:<port>
npm config set https-proxy http://<username>:<password>@<proxy-server-url>:<port>
```

### Setting Up a Package Configuration
Node.js package configurations are contained in a file called `package.json` that you can find at the root of each project.
```
npm init
npm init --yes # with default values
```
https://docs.npmjs.com/files/package.json

#### Versioning a package
npm supports semantic versioning, this means there are **patch**, **minor** and **major** releases.
```
npm version patch # 1.0.0 => 1.0.1
npm version minor # 1.0.1 => 1.1.0
npm version major # 1.1.0 => 2.0.0
npm version 3.1.4 # 2.0.0 => 3.1.4
```

### Installing Packages
```
npm install <package-name>[,<package-name>,...]
# or 
npm i ...
```
```
# packages available locally
npm install <local path>
# packages available as a git repository
npm install <git remote url>
# packages from a specific repository
npm install --registry=http://myreg.mycompany.com <package name>
```
If you already have a `package.json` file in your current working directory and dependencies are defined in it, then `npm install` will automatically resolve and install all dependencies listed in the file.

#### Install a specific version of a package
```
npm install <package-name>@<version>
```
```
npm install <package-name>@<version range>
# eg.: npm install lodash@">=4.10.1 <4.11.1"
```
```
npm install <name>@latest
```
#### Add the installed package to your package.json as a dependency
```
npm install --save <name> # Install dependencies
# or
npm install -S <name> # shortcut version --save
# or
npm i -S <name>
```
```
npm install --save-dev <name> # Install dependencies for development purposes
# or
npm install -D <name> # shortcut version --save-dev
# or
npm i -D <name>
``` 
#### Install binaries intended to be used via the command line
```
npm install --global <name>
# or
npm install -g <name>
# or
npm i -g <name>
```
#### List of all the installed packages
```
npm list
npm list <package-name>
```
### Uninstall a package
```
npm uninstall <package-name>
```

## References
- David Herron: Node.JS Web Development
- Sandro Pasquali: Mastering Node.js