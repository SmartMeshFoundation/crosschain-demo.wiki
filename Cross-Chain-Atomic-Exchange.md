smartraiden 和 lighting network 进行跨链原子资产交换
问题
1. Alice在某个信息发布网站上发布信息,希望用1个BTC置换100个 SMT
2. Bob看到以后,和Alice进行沟通,达成交换意⻅
那么Alice 和 Bob 如何 不需要借助任何第三方实现原子资产置换呢
实现方法
1. Bob和 Alice 分别启动自己的 ExChange 服务
Exchange 服务会启动响应的SmartRaiden和Lnd
假设 Alice 在SmartRaiden的节点 使用的私钥为 SA_Priv, 公钥为 SA, 在 Lnd 节点使用的私钥为 LA_Priv, 公钥为 LA
假设 Bob 在 SmartRaiden 节点使用的私钥为 SB_Priv, 公钥为 SB, 在 Lnd 节点使用的私钥为 LB_Priv, 公钥为 LB
2. Bob 的Exchange 服务
2.1 Bob发起交易,指定Secret,金额为100,token 为 SMT,接收方为 SA
-->调用 Transfer 接口
2.2 Bob 等待是否收到一个金额为1BTC,密码 hash 为 Sha256(Secret),
-->通过 listinvoices接口轮询
2.3 收到以后,允许自己的 SmartRaiden 响应 SecretRequest
  
 -->通过/api/1/allowrevealsecret 接口
3. Alice 的ExChange 服务
3.1 Alice 在 SmartRaiden 上等待是否收到了来自 Bob 的100个 SMT交易
-->通 过/api/1/getunfinishedreceivedtransfer/:tokenaddress/:locksecrethas h接口轮询
3.2 一旦收到, Alice 校验该交易是否有效,比如 Expiration 时间是否足 够,必须大于125分钟(500Spectrum 块)
3.3 如果都一致,那么通过向自己的 Lnd 注册这个 PaymentReq,并指 定过期时间为100分钟, secretHash
-->SendPaymentSync 接口
3.5 检测 Lnd 是否收到了密码,如果收到了,立即向 自己的
SmartRaiden 注册密码
--> 根据 SendPaymentSync 的返回得到密码,调
用/api/1/registersecret注册密码 时序图
    
        Alice's Exchange Alice's Lnd Alice's smartraiden space Bob's smartraiden
Bob's Lnd Bob's Exchange
可以用我的100SMT 换你的1个 BTC?
MediatedTransfer(Secret,100SMT,from Bob to Alice,Expiration=600)
send payment to bob(1BTC,secertHash,Expiration=10Block)
准备好接收金额为1BTC,密码为 Secret 的交易
      ediatedTransfer 向bob发起闪电网络交易(1BTC,secertHash,Expiration=10Block)
       注册
凭 Secret
换回1BTC
收到了有效的 HTLC
  loop [ bob
收到了来自 A
 send secret to Alice,开始正常雷电交易
wait ]
lice 的1BTC?
   响应来自 Alice's smartraiden 的 SecretRequest
    loop [ alice wait ]
是否收到了 Secret( 包括链上注册的密码)
  密码
             Alice's Exchange Alice's Lnd Alice's smartraiden space Bob's smartraiden
smartraiden 接口设计 1. 发起交易
POST /api/1/transfer/:token/:receipt
Bob's Lnd
Bob's Exchange
 type TransferData struct {
Initiator string `json:"initiator_address"`
}
    Target
    Token
    Amount
    Secret
    Fee
IsDirect
string `json:"target_address"` string `json:"token_address"` *big.Int `json:"amount"`
string `json:"secret"` *big.Int `json:"fee"`
bool `json:"is_direct"`
2. 允许响应SecretRequest
POST /api/1/allowrevealsecret/
没问题
send Transfer to Alice ,Secret,100,SMT
  收到了有效的 M
 
 {
"lock_secret_hash":"0xaaaa", "token_address":"0xbbbbb",
}
设置交易发起方对应的这个 SecretRequest 允许响应
3. 查询未完成收到交易
GET /api/1/getunfinishedreceivedtransfer/:tokenaddress/:locksecrethash
type TransferData struct {
Initiator string `json:"initiator_address"`
          Target
         Token
         Amount
4. 注册密码
POST /api/1/registersecret
{
"secret":"0xaaaaaaa", "token_address":"0xbbbbbbb",
}
将密码注册到相应的 channel 中,并且将 secret 也注册到对应的 TargetStateManager
其他
闪电网络中密码的 hash 值计算方式为
rHash := sha256.Sum256(paymentPreimage[:])