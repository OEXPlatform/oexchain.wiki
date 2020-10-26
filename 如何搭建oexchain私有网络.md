```
服务器环境最低要求(Server environment minimum requirements)：
系统版本(System version)： Ubuntu 18.04 64位
带宽(Bandwidth)：10Mbps
CPU(CPU):4核 
硬盘(Hard disk):256G
内存(Memory)：8GB
```




### 1：下载oexchain代码并编译

```
>git clone https://github.com/oexplatform/oexchain.git
>cd oexchain
>make
```
注意：同步master分支

### 2:修改genesis.json文件中的矿工配置
默认出块账号是oexchain.founder,我们需要将其对应的公钥修改为我们自己的公钥（在这之前需要有自己的公私钥对）；

```
>cd build
>vim genesis.json
```
找到文件中的oexchain.founder，将其对应的pubKey修改为自己的公钥
### 3：启动自己的链(单节点)

```
>cd bin
>nohup ./oex --genesis=../genesis.json --datadir=./data/  --http_host 0.0.0.0 --http_port 8080  --miner_start --contractlog --http_modules=fee,miner,dpos,account,txpool,oex &
>tail -f nohup.out   // 查看输出日志
```
启动参数说明：
1. miner_start：启动挖矿功能
2. contractlog：指记录内部交易，可供RPC查询
3. http_modules=fee,miner,dpos,account,txpool,oex：指开放fee,miner,dpos,account,txpool,oex的RPC接口
4. genesis=../genesis.json：指定genesis文件
5. datadir=./data/: 指定区块数据存储目录
6. http_host 0.0.0.0 --http_port 8080: 对外部开通RPC接口（记得打开服务器防火墙端口）
- 注意：此时链还不能正常工作，查看日志时会发现以下错误

```
ERROR[05-21|13:07:12.003] failed to mint the block      
timestamp=1558415232000000000 err="illegal candidate pubkey"
```
这个错误的原因是我们还没配置矿工的私钥，只有配置私钥后矿工才能正确签名出块，所以还需要执行下面的命令才行：

```
>./oex miner -i ./data/oex.ipc setcoinbase "oexchain.founder" privateKey.txt
>tail -f nohup.out  // 此时能看到开始正常出块了
```
- privateKey.txt里存放的是私钥，注意私钥不需要带0x前缀，此命令执行完后记得删除privateKey.txt这个文件，以防私钥泄露
- 矿工重启后，以上配置私钥的命令需要重新执行才行，并且还需要通过rpc接口依次调用miner_stop和miner_force才能恢复正常出块

### 4：启动多节点的链(在同一台服务器上启动三个节点，其中一个出块节点，两个同步节点，注意，此步骤与第3步无关，所有节点启动过程需要重新按下面指示操作)
- 先修改配置文件genesis.json，将bootnodes中的节点信息ip:port修改为创世节点的信息，譬如创世节点所在机器的IP地址是120.20.20.20，P2P端口为2018，则在bootnodes中添加：

```
"bootnodes": ["fnode://a85ccab0374c60ddea0a63b521ae3f8475100ff4e116090d6798a8618ceea193f5b7deffc14627b2f61bc374336983f6a6c6ed979478590d49906e8ce6041a18@120.20.20.20:2018"],
```
> 注意：如果使用阿里或AWS等云服务商的服务器，请先开通端口，否则P2P节点无法通过公网IP相互访问

- 先启动出块节点，注意P2P端口号未显示配置，为默认的2018，同时开启挖矿参数并设置矿工私钥
```
>cd bin
>nohup ./oex --genesis=../genesis.json --datadir=./data/node1 --miner_start --contractlog --http_modules=fee,miner,dpos,account,txpool,oex >> node1.log &
>tail -f node1.log    // 查看输出日志
>./oex miner -i ./data/node1/oex.ipc setcoinbase "oexchain.founder" privateKey.txt
```
- 再启动两个同步节点，P2P端口号分别配置为2019和2020，将其中一个节点的RPC开放给外界访问，需要将http_host设置为0.0.0.0（默认只能本机访问）， http_port端口为8080
```
>cd bin
>nohup ./oex --genesis=../genesis.json --datadir=./data/node2 --p2p_listenaddr :2019  --http_host 0.0.0.0 --http_port 8080 --ws_port 8081 --contractlog --http_modules=fee,miner,dpos,account,txpool,oex >> node2.log &
>nohup ./oex --genesis=../genesis.json --datadir=./data/node3 --p2p_listenaddr :2020  --http_port 8090 --ws_port 8091 --contractlog --http_modules=fee,miner,dpos,account,txpool,oex >> node3.log &
```

### 相关问题：
- 问题1：私链如何修改一个挖矿周期的时长？
- 答：需要在创世文件中进行配置，公链源码目录build文件夹下有genesis.json这个文件，里面有配置信息："epchoInterval":10800000，这里单位是毫秒，即3小时是一个周期，修改这里的配置重启即可改变挖矿周期，需要注意的是，在启动链的时候必须指定此参数:--genesis=genesis.json。


- 问题2：我想把原来的链数据清空，然后从0开始出块，该怎么做？
- 答：先kill原有的私链进程，然后清空数据目录下所有数据（如清空./data目录下的所有数据），再按照“3：启动自己的私链”中描述的过程执行一遍即可。

