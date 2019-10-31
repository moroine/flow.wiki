## Editor setup

In order to provide editor support, we must use [Merlin](https://github.com/ocaml/merlin). Merlin is an editor service that provides modern IDE features for OCaml.

You can install `Merlin` using opam:

```bash
opam install merlin
```

Merlin rely on `.merlin` files, in order to generate theses files, we will use [Dune](https://github.com/ocaml/dune). Dune is a build system designed for OCaml/Reason projects.

> Note: Dune should be installed already, when we [created the opam switch](https://github.com/moroine/flow/wiki/Getting-Started#install-dependencies). If not already, you can install it using Opam `opam install dune`.

To generate `.merlin` files, you need to run the following command.

```bash
dune build @src/check
```

Now, you should have one `.merlin` file in each subdirectory under `src` folder.

### Visual Studio Code

In order to provide editor support for VS Code, you can install [Reason Language Server](https://github.com/jaredly/reason-language-server).

You should now be able to navigate through code in your IDE.

## Build

In the Getting Started page we saw how to build, but while debugging it can faster to use:

```bash
make build-flow-debug
```

> Note: You might time to time need to run `make clean` in order to fix compilation errors.

## Debug

### Sandbox

Being able to test changes on a small example is essential. First, let's create a directory to put our sandbox.

```bash
mkdir sandbox
```

Let's now add out Javascript file we want to test.

```typescript
// sandox/index.js
// @flow
function square(n: number): number {
  return n * n;
}

square("2"); // Error!
```

In order to run flow on our `index.js`, we need to init by running:

```bash
# execute inside ./sandbox
../bin/flow init
```

We can now try to type check our `index.js`:

```bash
# execute inside ./sandbox
../bin/flow check index.js
```

### Debugger

First, we need to install [Ocamlearlybird](https://github.com/hackwaly/ocamlearlybird). Ocamlearlybird is a debug adapter.

```bash
opam install earlybird
```

#### Visual Studio Code

To use Ocamlearlybird from VS Code, we need to install [	
OCaml Debugger](https://marketplace.visualstudio.com/items?itemName=hackwaly.ocaml-debugger) plugin.

Then create a basic launch configuration under `.vscode/launch.json`:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "OCaml",
      "type": "ocaml-debugger",
      "request": "launch",
      "program": "${workspaceFolder}/bin/flow",
      "console": "internalConsole",
      "stopOnEntry": false,
      "arguments": [
        "check",
        "${workspaceFolder}/sandbox/index.js",
        "--max-workers=0",
        "--merge-timeout=0",
        "--verbose-indent"
      ],
      "debugServer": 4711
    }
  ]
}
```

Let's now add a breakpoint in `src/typing/flow_js.ml` in `__flow` function.

Before starting debugging, we need to start Ocamlearlybird in a new terminal:

```bash
ocamlearlybird --server --port 4711
```

Now we can start debugging in VS Code, and execution should stop at our breakpoint.

> Note: if Ocamlearlybird exit with message `Fatal error: exception Failure("No debug symbols.")`, make sure to build flow using `make build-flow-debug`.