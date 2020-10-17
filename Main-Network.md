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

`nohup ./oex --genesis=../genesis.json --datadir=./mainnetData --contractlog --p2p_listenaddr :9090 --http_host 0.0.0.0 --http_port 8080 --ws_port 8081 --http_modules=fee,miner,dpos,account,txpool,oex >> mainnet.log &`

`./oex --ipcpath mainnetData/oex.ipc p2p add fnode://39d9c0d40b01d5e588d492e3b528868d37b1fe69bdfb1fe502aee0b2ffa79cd30da464bf00883f0f511ad36c499414148b3104f058734ff6132d17e90e6bb222@47.95.192.213:8080`