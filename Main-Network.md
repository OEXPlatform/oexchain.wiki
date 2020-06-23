## Main Network

### How to join on the oexchain main network?

#### Development environment

oex version

- v0.0.21 and higher

[Go](https://golang.org/) version:

- go1.9.2 and higher

Currently supports the following operating systems:

- Ubuntu 16.04
- Ubuntu 18.04
- MacOS Darwin 10.12 and higher

#### Building the source

To download all of the code in `$GOPATH/src/github.com/oexplatform`:

`git clone https://github.com/oexplatform/oexchain`

Enter the project directory

`cd oexchain`

To build the full suite of utilities:

`make all`

the `oex` and `oexfinder` in `./build/bin`

#### Start node

On current project directory

`./build/bin/oex --genesis=./build/genesis.json --p2p_id 1`
