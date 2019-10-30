## Installation

### Opam

#### OSX

```bash
# Homebrew
brew install gpatch
brew install opam
```

For other distributions, please check [Ocaml official documentation](https://ocaml.org/docs/install.html)

### Ocaml

#### Using Opam

```bash
# environment setup
opam init
eval `opam env`
```

For alternative installation, please check [Ocaml official documentation](https://ocaml.org/docs/install.html)

### Install dependencies

```bash
cd path/to/flow
# create local switch
opam switch create .
```

## Building Project

```bash
# should create flow binary under ./bin/flow
make
```

## Running tests

Flow currently contains 2 tests suites, a legacy one in `./tests` and a new one in `./newtests`.

### Legacy tests

You can run all tests using:

```bash
./runtests.sh ./bin/flow
```

### New tests

In order to run new tests, you'll need to install [js_of_ocaml](https://ocsigen.org/js_of_ocaml/3.1.0/manual/overview)

```bash
opam install js_of_ocaml js_of_ocaml-ppx js_of_ocaml-lwt
```

Install javascript dependencies:

```bash
yarn install
```

You can now run tests using:

```bash
./tool test
```