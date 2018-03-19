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

## References
- David Herron: Node.JS Web Development
- Sandro Pasquali: Mastering Node.js