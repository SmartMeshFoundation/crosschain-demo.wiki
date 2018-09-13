# SmartRaiden 和 Lighting Network 进行跨链原子资产交换

### 准备步骤

#### SmartRaiden
在本地搭建一个Bob和Alice的环境，让他们建立通道。假设你已经安装好了 `go` `geth` `Spectrum`,如果没有请参考[安装说明](https://smartraiden.readthedocs.io/en/latest/installation_guide/)

##### 连接Spectrum测试链

连接Spectrum的测试链`testnet`
```
geth  --datadir=. --testnet --syncmode full     --ws --wsapi  "eth,admin,web3,net,debug,personal"   --rpc  --rpccorsdomain "*" --rpcapi "eth,admin,web3,net,debug,personal"   --wsaddr "0.0.0.0" --rpcaddr "0.0.0.0"   --wsorigins "*"

```

##### 启动节点
启动两个节点，分别是`Alice`和`Bob`
启动`Alice`
```
smartraiden --datadir=.smartraiden --api-address=0.0.0.0:5001 --listen-address=127.0.0.1:400001 --address="0x69c5621db8093ee9a26cc2e253f929316e6e5b92" --keystore-path ~/.ethereum/keystore  -password-file /file --eth-rpc-endpoint ws://127.0.0.1:18546 
```
启动`Bob`
```
smartraiden --datadir=.smartraiden --api-address=0.0.0.0:5002 --listen-address=127.0.0.1:40002 --address="0x31ddac67e610c22d19e887fb1937bee3079b56cd" --keystore-path ~/.ethereum/keystore --password-file /file --eth-rpc-endpoint ws://127.0.0.1:18546  
```
### Lnd
本地建议一个Bob和Alice的环境，让他们建立通道。
#### 连接Btcd测试链
默认你已经安装好了`btcd`和`lnd`，如果没有请参考[安装说明](https://dev.lightning.community/guides/installation/)

运行btcd,打开终端，然后运行
```
btcd --txindex --testnet --rpcuser=kek --rpcpass=kek
```
- `txindex`是必须的，以便`lnd`客户端能够从中查询历史交易`btcd`
- `testnet` 指定我们正在使用的`testnet`网络
- `rpcuser`和`rpcpass` 设置用于对`btcd`实例进行身份验证的默认密码

##### 启动节点
启动两个节点，分别是`Alice`和`Bob`
启动`Alice`
```
lnd --rpclisten=localhost:10001 --listen=localhost:10011 --restlisten=localhost:8001 --datadir=data --logdir=log --debuglevel=info --bitcoin.testnet --bitcoin.active --bitcoin.node=btcd --btcd.rpcuser=kek --btcd.rpcpass=kek 

```
- `rpclisten`：host：侦听RPC服务器的端口。这是应用程序与之通信的主要方式lnd
- `listen`：host：侦听传入P2P连接的端口。这是在网络层面，不同于Lightning频道网络和比特币/ Litcoin网络本身。
- `restlisten`：host：port，公开REST api，用于与lndHTTP 进行交互。例如，您可以通过向GET请求获取Alice的频道余额localhost:8001/v1/channels。
- `datadir`：lnd将存储数据的目录
- `logdir`：记录输出的目录。
- `debuglevel`：所有子系统的日志记录级别。可以设置为 trace，debug，info，warn，error，critical。
- `bitcoin.testnet`t：指定是否使用simnet或testnet
- `bitcoin.active`：指定比特币处于活动状态。还可以包括 --litecoin.active激活Litecoin。
- `bitcoin.node=btcd`：使用btcd完整节点与区块链连接。请注意，使用Litecoin时，选项是--litecoin.node=btcd。
- `btcd.rpcuser和--btcd.rpcpass`：btcd实例的用户名和密码。请注意，使用Litecoin时，选项为--ltcd.rpcuser 和--ltcd.rpcpass

启动`Bob`
```
lnd --rpclisten=localhost:10002 --listen=localhost:10012--restlisten=localhost:8002 --datadir=data --logdir=log --debuglevel=info --bitcoin.testnet --bitcoin.active --bitcoin.node=btcd --btcd.rpcuser=kek --btcd.rpcpass=kek 
```
为了不必每次都输入一堆命令，可以修改配置文件`lnd.conf`
- MacOS:`lnd.conf`位于：`/Users/[username]/Library/Application\ Support/Lnd/lnd.conf`
- Linux:`~/.lnd/lnd.conf`

```
datadir=data
logdir=log
debuglevel=info
debughtlc=true

bitcoin.active=1
bitcoin.testnet=1
bitcoin.node=btcd
btcd.rpchost=localhost
btcd.rpcuser=kek
btcd.rpcpass=kek
```
现在启动Alice节点我们只需要输入
```
lnd --rpclisten=localhost:10001 --listen=localhost:10011 --restlisten=localhost:8001
```
重新打开新的终端，创建`Alice`钱包密码
```
lncli --rpcserver=localhost:10001 --macaroonpath=data/admin.macaroon create
```
为了避免每次都输入`--rpcserver=localhost:1000X`和`--macaroonpath`标记,可以设置一些别名

```
alias lncli-alice="lncli --rpcserver=localhost:10001 --macaroonpath=data/admin.macaroon"
alias lncli-bob="lncli --rpcserver=localhost:10002 --macaroonpath=data/admin.macaroon"
```
`Bob`创建钱包同上

此时`Alice`和`Bob`就可以创建通道了，详细教程请参考[lnd api](https://api.lightning.community/rest/index.html).
到这里我们为了进行SmartRaiden 和 Lighting Network 进行跨链原子资产交换的准备工作就已经完成了，具体的实现方法如下。




### 问题
1. Alice 在某个信息发布网站上发布信息,希望用1个 BTC 置换100个 SMT
2. Bob 看到以后,和 Alice 进行沟通,达成交换意见
那么Alice 和 Bob 如何不需要借助任何第三方实现原子资产置换呢

### 实现方法

#### 1. Bob和 Alice 分别启动自己的 ExChange 服务
   Exchange 服务会启动响应的SmartRaiden和Lnd
  假设 Alice 在SmartRaiden的节点使用的私钥为 SA_Priv, 公钥为 SA, 在 Lnd 节点使用的私钥为 LA_Priv, 公钥为 LA
  假设 Bob 在 SmartRaiden 节点使用的私钥为 SB_Priv, 公钥为 SB, 在 Lnd 节点使用的私钥为 LB_Priv, 公钥为 LB
#### 2. Bob 的Exchange服务
  ##### 2.1 Bob发起交易,指定Secret,金额为100,token 为 SMT,接收方为 SA
  * -->调用 Transfer 接口
  ##### 2.2 Bob等待是否收到一个金额为1BTC,密码 hash 为 Sha256(Secret),  
  * -->通过 listinvoices接口轮询
  ##### 2.3 收到以后,允许自己的 SmartRaiden 响应 SecretRequest
  * -->通过/api/1/allowrevealsecret 接口
#### 3. Alice 的ExChange 服务
##### 3.1 Alice 在 SmartRaiden 上等待是否收到了来自 Bob 的100个 SMT交易 
* -->通过/api/1/getunfinishedreceivedtransfer/:tokenaddress/:locksecrethash接口轮询

##### 3.2 一旦收到, Alice 校验该交易是否有效,比如 Expiration 时间是否足够,必须大于125分钟(500Spectrum 块)
##### 3.3 如果都一致,那么通过向自己的 Lnd 注册这个 PaymentReq,并指定过期时间为100分钟,secretHash
* -->SendPaymentSync 接口

##### 3.4 检测 Lnd 是否收到了密码,如果收到了,立即向 自己的SmartRaiden 注册密码 
* -->根据 SendPaymentSync 的返回得到密码,调用/api/1/registersecret注册密码

### 时序图

![](https://raw.githubusercontent.com/SmartMeshFoundation/Atmosphere/master/docs/images/CrossChainAtomicExchange.png)

### SmartRaiden 接口设计

1. 发起交易
  POST /api/1/transfer/:token/:receipt
```go
type TransferData struct {
	Initiator      string   `json:"initiator_address"`
	Target         string   `json:"target_address"`
	Token          string   `json:"token_address"`
	Amount         *big.Int `json:"amount"`
	Secret         string   `json:"secret"`
	Fee            *big.Int `json:"fee"`
        IsDirect       bool     `json:"is_direct"`
}
```

2. 允许响应 SecretRequest
  POST  /api/1/allowrevealsecret/
  ```
  {
      "lock_secret_hash":"0xaaaa",
      "token_address":"0xbbbbb",
  }
  ```
   设置交易发起方对应的这个 SecretRequest 允许响应

3. 查询未完成收到交易
  GET /api/1/getunfinishedreceivedtransfer/:tokenaddress/:locksecrethash
```go   
   type TransferData struct {
	Initiator         string   `json:"initiator_address"`
	Target            string   `json:"target_address"`
	Token             string   `json:"token_address"`
	Amount            *big.Int `json:"amount"`
        LockSecretHash    string   `json:"lock_secret_hash"`
        Expiration        uint64  //相对于当前块还有多少块过期
}
```
4. 注册密码
  POST /api/1/registersecret
  ```
  {
      "secret":"0xaaaaaaa",
      "token_address":"0xbbbbbbb",
  }
  ```
 将密码注册到相应的 channel 中,并且将 secret 也注册到对应的 TargetStateManager


## 其他
闪电网络中密码的 hash 值计算方式为
rHash := sha256.Sum256(paymentPreimage[:])