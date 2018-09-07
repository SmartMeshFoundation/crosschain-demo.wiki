# Cross-Chain Atomic Exchange
***

## Cross-Chain Atomic Assets Exchange between SmartRaiden and Lightning Network
*** 

### Background

1. Alice posters a message that she wishes to convert 1 BTC into 100 SMT. 
2. Bob notices that message, and makes a deal with Alice. So how should they achieve token swawp without any third-party involved ?

### Implementation

1. Alice and Bob starts up their own Exchange Service, respectively.

This Exchange Service will start responding SmartRaiden and Lnd. 

Assume that private key Alice uses on SmartRaiden node is `SA_Priv`, public key is `SA`, and `LA_Priv` is private key she usees on Lnd, public key is `LA`. 

As to Bob, his private key on SmartRaiden node is `SB_Priv`, public key is `SB`. On the Lnd, his private key is `LB_Priv`, public key is `LB`. 

2. Exchange Service of Bob

- Bob starts transaction, assigns the Secret, token amount is 100, and token type is SMT, recipient is SA. 

    - Invoke `Transfer` API. 

- Bob waits for a transfer with 1 BTC token amount and Sha256(Secret) as secret hash. 

    - Round-Robin API `listinvoices` 

- After receiving that, Bob allows his own SmartRaiden node responds to Alice's `SecretRequest`.

    - Via `/api/1/allowrevealsecret` API

3. Exchange Service of Alice

- Alice's SmartRaiden node waits for a 100 SMT tranfer. 

    - Via `/api/1/getunfinishedreceivedtransfer/:tokenaddress/:locksecrethash`

- Once received, Alice verifies the validation of this transfer, such as if there is enough time period for `Expiration` (must be longer than 125 minutes or 500 Spectrum blocks).

- If no fault occurs, then Alice registers this payment to Bob assigning timeout as 100 minutes, and secretHash.

    - `SendPaymentSync` API

- Alice checks that whether Lnd gets secret from Bob's Lnd. If so, she immediately register this secret on her own SmartRaiden.

    - Get the secret by `SendPaymentSync` and register secret by `/api/1/registersecret`. 

### Sequence Diagram

![](https://raw.githubusercontent.com/SmartMeshFoundation/Atmosphere/master/docs/images/en_CrossChainAtomicExchange.png)

### Interface Design of SmartRaiden

1. Start up Transfer 
`POST /api/1/transfer/:token/:receipt` 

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

2. Allow Response 
`POST /api/1/allowrevealsecret/`

    ```
    {
        "lock_secret_hash":"0xaaaa",
        "token_address":"0xbbbbb",
    }
    ```

3. Check unfinished received transfer 
`GET /api/1/getunfinishedreceivedtransfer/:tokenaddress/:locksecrethash`


4. Register Secret 
`POST /api/1/registersecret` 

register secret into relavent channel, and TargetStateManager. 

### Supplemenrary
The method to calculate secret hash of lnd is 
    `rHash := sha256.Sum256(paymentPreimage[:])`
