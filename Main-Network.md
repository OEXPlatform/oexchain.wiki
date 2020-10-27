#### 运行环境搭建

[Go](https://golang.org/) 版本:

- go1.9.2+ （推荐安装最新版本即可） 

可支持的操作系统:

- Ubuntu 16.04
- Ubuntu 18.04
- MacOS Darwin 10.12 and higher

#### 编译源码

1：将公链源码下载到 `$GOPATH/src/github.com/oexplatform`:

`git clone https://github.com/oexplatform/oexchain`

2：进入项目根目录

`cd oexchain`

3：编译

`make all`

编译结束后`./build/bin`目录下将会有`oex` 和 `oexfinder` 两个可执行文件 

#### 启动节点

进入`./build/bin`目录后按序执行以下命令：


```
// 9090端口号是P2P节点的端口，会同外部的节点进行连接，如果是在云服务器上跑的节点，记得开通此端口的TCP和UDP安全服务，否则外部节点可能无法同此节点连接
# nohup ./oex --genesis=../genesis.json --datadir=./mainnetData --contractlog --p2p_listenaddr :9090 --http_modules=fee,miner,dpos,account,txpool,oex >> mainnet.log &

//如果是国内节点，可以用以下节点同步数据
# ./oex --ipcpath mainnetData/oex.ipc p2p add fnode://39d9c0d40b01d5e588d492e3b528868d37b1fe69bdfb1fe502aee0b2ffa79cd30da464bf00883f0f511ad36c499414148b3104f058734ff6132d17e90e6bb222@47.95.192.213:9090

//如果是海外节点，可以用以下节点同步数据
# ./oex --ipcpath mainnetData/oex.ipc p2p add 
fnode://7a0cbae6633e08e25511150a751ae317e501ed6dbec4aa495aaac43d50b2848dddfee089ceab144127e67f3b682e3b0dcbe2a1d52e7c29313c1bc9d996298aac@47.242.30.88:9090
```


命令执行成功后，查看mainnet.log文件，正常情况下，节点将会批量同步主网的历史区块数据，直到跟上最新区块为止。
##### 如果需要做出块节点，还需在`./build/bin`目录执行以下两步操作：

第一步：
```
./oex miner -i ./mainnetData/oex.ipc setcoinbase "your_account" privateKey.txt
```
- privateKey.txt里存放的是私钥，注意私钥不需要带0x前缀，此命令执行完后记得删除privateKey.txt这个文件，以防私钥泄露
- 矿工重启后，以上配置私钥的命令需要重新执行才行

第二步：

```
./oex miner start -i ./mainnetData/oex.ipc
```
此步完成后，节点便满足了参与出块的必要条件，等到竞选成功后便可出块