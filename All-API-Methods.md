## API Methods
All API methods are static and are available inside [Manager.cs](https://github.com/chainofindustry/ElrondUnityDevelopmentTools/blob/main/Assets/ElrondUnityTools/Scripts/Manager.cs)

***

### Connect

This is required before making any blockchain transaction. It is used to initialize the WalletConnect socket used for Maiar connection.
```C# 
/// <param name="OnWalletConnected">Callback triggered when user wallet connected</param>
/// <param name="OnWalletDisconnected">Callback triggered when user wallet disconnected</param>
/// <param name="qrImage">The image component that will display the QR for Maiar login</param>
public static void Connect(UnityAction<AccountDto> OnWalletConnected, UnityAction OnWalletDisconnected, Image qrImage)
```

Usage example:
```C# 
//method call
ElrondUnityTools.Manager.Connect(OnConnected, OnDisconnected, qrImage);

private void OnConnected(AccountDto connectedAccount)
{
    //do actions with the connected wallet
}

private void OnDisconnected()
{
    //do actions when wallet disconected from the app
}
```
***
### Is Wallet Connected

Simple check for connection status
```C# 
/// <returns>true - if connection to the wallet is active</returns>
public static bool IsWalletConnected()
```
Usage example:
```C# 
//method call
if (ElrondUnityTools.Manager.IsWalletConnected() == true)
{
    //do something if connection is active
}
```

***

### Deep Link Login
Login from the same mobile device that has the Maiar app already installed. It will automatically open the Maiar app.
The Connect method must be called first.
```C# 
public static void DeepLinkLogin()
```
Usage example:
```C# 
ElrondUnityTools.Manager.DeepLinkLogin();
```

***
### Send EGLD Transaction
Send an EGLD transaction for signing to the Maiar wallet. After the signing, the transaction is automatically broadcasted to the blockchain.
```C# 
/// <param name="destinationAddress">The erd address of the receiver</param>
/// <param name="amount">Amount of EGLD to send(in decimals)</param>
/// <param name="data">An optional custom message</param>
/// <param name="TransactionStatus">Callback to track the status of the transaction. At complete, the message will be the transaction hash</param>
public static void SendEGLDTransaction(string destinationAddress, string amount, string data, UnityAction<OperationStatus, string> TransactionStatus)
```
Usage example:
```C#
//Method call
ElrondUnityTools.Manager.SendEGLDTransaction("erd1jza9qqw0l24svfmm2u8wj24gdf84hksd5xrctk0s0a36leyqptgs5whlhf", "0.001", "You see this?", SigningStatusListener);

/// <summary>
/// Track the status of the signing transaction
/// </summary>
/// <param name="operationStatus"></param>
/// <param name="message">if the operation status is complete, the message is the txHash</param>
private void SigningStatusListener(ElrondUnityTools.OperationStatus operationStatus, string message)
{
    if (operationStatus == ElrondUnityTools.OperationStatus.Complete)
    {
        //save transaction hash
        //txHash = message;
        //check transaction status
    }
}
```

***
### Send ESDT Transaction
Send an ESDT transaction for signing to the Maiar wallet. After the signing the transaction is automatically broadcasted to the blockchain.
```C# 
/// <param name="destinationAddress">The erd address of the receiver</param>
/// <param name="token">Token to send</param>
/// <param name="amount">Amount of token to send(in decimals)</param>
/// <param name="TransactionStatus">Callback to track the status of the transaction. At complete, the message will be the transaction hash</param>
public static void SendESDTTransaction(string destinationAddress, ESDTToken token, string amount, UnityAction<OperationStatus, string> TransactionStatus)
```
Usage example:
```C#
//Method call
ElrondUnityTools.Manager.SendESDTTransaction("erd1jza9qqw0l24svfmm2u8wj24gdf84hksd5xrctk0s0a36leyqptgs5whlhf",ElrondUnityTools.SupportedESDTTokens.USDC, "0.1", SigningStatusListener);

/// <summary>
/// Track the status of the signing transaction
/// </summary>
/// <param name="operationStatus"></param>
/// <param name="message">if the operation status is complete, the message is the txHash</param>
private void SigningStatusListener(ElrondUnityTools.OperationStatus operationStatus, string message)
{
    if (operationStatus == ElrondUnityTools.OperationStatus.Complete)
    {
        //save transaction hash
        //txHash = message;
        //check transaction status
    }
}
```

***

### Load wallet NFTs
Load metadata from all NFT properties from the connected wallet. From the metadata, the media files can be downloaded.
```C# 
/// <param name="LoadNFTsComplete">Callback triggered on load finish. Receives the metadata for each NFT as parameter</param>
public static void LoadWalletNFTs(UnityAction<OperationStatus, string, NFTMetadata[]> LoadNFTsComplete)
```
Usage example:
```C#
//Method call
ElrondUnityTools.Manager.LoadWalletNFTs(LoadNFTComplete);

/// <summary>
/// Listener triggered when NFT metadata is loaded
/// </summary>
/// <param name="operationStatus">Completed, In progress or Error</param>
/// <param name="message">additional message</param>
/// <param name="allNfts">All metadata properties serialized as NFTMetadata type</param>
private void LoadNFTComplete(ElrondUnityTools.OperationStatus operationStatus, string message, ElrondUnityTools.NFTMetadata[] allNfts)
{
      if (operationStatus == ElrondUnityTools.OperationStatus.Complete)
      {
            //after all metadata is loaded display the NFTs
            for (int i = 0; i < allNfts.Length; i++)
            {
                  DisplayNft(allNfts[i]);
            }
      }
      else
      {
            Debug.Log(operationStatus + " " + message);
      }
}
```

***

### Send NFT Transaction
Send an NFT to the destination address. After the signing, the transaction is automatically broadcasted to the blockchain.
```C# 
/// <param name="destinationAddress">the address to send the NFT to</param>
/// <param name="collectionIdentifier">the collection ID</param>
/// <param name="nftNonce">nonce of the NFT, you can get it from metadata</param>
/// <param name="quantity">number of units to send</param>
/// <param name="TransactionStatus">Callback to check the transaction status</param>
public static void SendNFT(string destinationAddress, string collectionIdentifier, int nftNonce, int quantity, UnityAction<OperationStatus, string> TransactionStatus)
```
Usage example:
```C#
//Method call
ElrondUnityTools.Manager.SendNFT("erd1jza9qqw0l24svfmm2u8wj24gdf84hksd5xrctk0s0a36leyqptgs5whlhf", "ADT-8daf0d", 3560, 1, CompleteListener);

/// <summary>
/// Track the status of the send NFT transaction
/// </summary>
/// <param name="operationStatus">Completed, In progress or Error</param>
/// <param name="message">if the operation status is complete, the message is the txHash</param>
private void CompleteListener(ElrondUnityTools.OperationStatus operationStatus, string message)
{
      if (operationStatus == ElrondUnityTools.OperationStatus.Complete)
      {
           //save transaction hash
           //txHash = message;
           //check transaction status
      }
}
```

***

### Query a Smart Contract
To get any information about SC, a query needs to be performed.
```C#
/// <param name="scAddress">The address of the smart contract</param>
/// <param name="methodName">The method to call</param>
/// <param name="args">The list of arguments</param>
/// <param name="QueryComplete">Callback to get the result of the query after finished</param>
public static void MakeSCQuery(string scAddress, string methodName, string[] args, UnityAction<OperationStatus, string, SCData> QueryComplete)
```
Usage example:
```C#
//Method call. This will call the getSum method from the above SC
//If the method you are calling has no parameters, send null as a param 
ElrondUnityTools.Manager.MakeSCQuery("erd1qqqqqqqqqqqqqpgqmm2m825y2t9nya0yqeg3nqlh2q50e7pd0eqq98uw2e", "getSum", null, QueryComplete);

/// <summary>
/// Triggered when Smart contract query is complete
/// </summary>
/// <param name="operationStatus">Completed, In progress or Error</param>
/// <param name="message">additional message</param>
/// <param name="data">deserialized returned data</param>
private void QueryComplete(ElrondUnityTools.OperationStatus operationStatus, string message, ElrondUnityTools.SCData data)
{
      if (operationStatus == ElrondUnityTools.OperationStatus.Complete)
      {
            //the returned data is an array(I do not know at this point how to create a SC that returns an Array of data instead of a single element)
            string encodedText = data.returnData[0];

            //convert the received data to bytes
            byte[] bytes = Convert.FromBase64String(encodedText);

            //convert the bytes array so hex
            string hexString = Erdcsharp.Domain.Helper.Converter.ToHexString(bytes);

            //convert the hex string to your data type(int, float, string, etc) 
            //in this case the return data is an int
            int result = Convert.ToInt64(hexString, 16);
            Debug.Log(result);
      }
      else
      {
            Debug.LogError(message);
      }
}
```

***

### Call a Smart Contract Method
A Smart Contract method call will execute a code inside the Smart Contract. The data payload of the transaction delivers these calls to the blockchain so it needs to be signed by the user.
```C#
/// <param name="scAddress">The address of the smart contract</param>
/// <param name="methodName">The method to call</param>
/// <param name="gas">The gas required to execute the called SC method</param>
/// <param name="CallStatus">Callback to get the result of the call</param>
/// <param name="args">The list of arguments, can be numeric or string</param>
public static void CallSCMethod(string scAddress, string methodName, long gas, UnityAction<OperationStatus, string> CallStatus, params object[] args)
```
Usage example:
```C#
//Method call
ElrondUnityTools.Manager.CallSCMethod("erd1qqqqqqqqqqqqqpgqmm2m825y2t9nya0yqeg3nqlh2q50e7pd0eqq98uw2e", "add", 1500000, CallStatus, 10);

/// <summary>
/// Listener for the call response
/// </summary>
/// <param name="operationStatus">Completed, In progress or Error</param>
/// <param name="message">additional message</param>
private void CallStatus(ElrondUnityTools.OperationStatus operationStatus, string message)
{
      if (operationStatus == ElrondUnityTools.OperationStatus.Complete)
      {
            //on operation status Complete the message is the transaction hash
            txHash = message;
            Debug.Log("Tx Hash: " + txHash);
            //check the CheckTransactionStatus page for more info
            ElrondUnityTools.Manager.CheckTransactionStatus(txHash, SCTransactionListener, 1);
      }
      if (operationStatus == ElrondUnityTools.OperationStatus.Error)
      {
            //do something
      }
}


/// <summary>
/// Listener for the SC transaction status 
/// </summary>
/// <param name="operationStatus">Completed, In progress or Error</param>
/// <param name="message">additional message</param>
private void SCTransactionListener(ElrondUnityTools.OperationStatus operationStatus, string message)
{
      if (operationStatus == ElrondUnityTools.OperationStatus.Complete)
      {
            if (message == "pending")
            {
                  ElrondUnityTools.Manager.CheckTransactionStatus(txHash, SCTransactionListener, 1);
            }
            else
            {
                  if (message == "success")
                  {
                        //do something 
                  }
            }
      }
}
```

***

### Check Transaction Status
Check the status of a specific transaction (whether it is processed or not by the blockchain)
```C#
/// <param name="txHash">The hash of the transaction obtained after signing</param>
/// <param name="TransactionStatus">Callback to track the result</param>
/// <param name="delay">Time to wait before querying the tx status. A tx takes some time to process so some delays are good to limit the usage of the APIs</param>
public static void CheckTransactionStatus(string txHash, UnityAction<OperationStatus, string> TransactionStatus, float delay)
```
Usage example:
```C#
//Method call
ElrondUnityTools.Manager.CheckTransactionStatus(txHash, BlockchainTransactionListener, 1);

private void BlockchainTransactionListener(ElrondUnityTools.OperationStatus operationStatus, string message)
{
    if (operationStatus == ElrondUnityTools.OperationStatus.Complete)
    {
        if (message == "pending")
        {
            //check again later
            ElrondUnityTools.Manager.CheckTransactionStatus(txHash, BlockchainTransactionListener, 1);
        }
        else
        {
            if (message == "success")
            {
                //refresh account
            }
         }
    }
}
```

***



### Make a GET request
Get requests are used to receive information from the blockchain. 
```C#
/// <param name="url">Get API url</param>
/// <param name="CompleteMethod">Complete listener (operation status, error message, return data)</param>
public static void GetRequest(string url, UnityAction<OperationStatus, string, string> CompleteMethod)
```

Here is a simple example used to get the info about an erd address.
```C#
//construct the url for the Get request
string url = "https://devnet-api.elrond.com/accounts/erd1jza9qqw0l24svfmm2u8wj24gdf84hksd5xrctk0s0a36leyqptgs5whlhf";

//make the Get request
ElrondUnityTools.Manager.GetRequest(url, CompleteMethod);

//receive the result inside Complete Method
private void CompleteMethod(ElrondUnityTools.OperationStatus operationStatus, string message, string resultJson)
{
      if(operationStatus == ElrondUnityTools.OperationStatus.Complete)
      {
            Debug.Log(resultJson);
      }
      else
      {
            Debug.LogError(message + " " + resultJson);
      }
}
```
The result will always be a json file. 
In this case it looks like this:
```C#
{"address":"erd1jza9qqw0l24svfmm2u8wj24gdf84hksd5xrctk0s0a36leyqptgs5whlhf","balance":"213000000000000000","nonce":0,"shard":1,"rootHash":"Z/OOLNyL3UhuI+zK98Mq2cW4ypMy0OSHCYuUe0J4fSI=","txCount":80,"scrCount":0,"developerReward":"0"}
```

***
### Make a POST request
Post requests are used to send information to the blockchain and receive a response.  
```C#
/// <param name="url">Post url</param>
/// <param name="jsonData">json data to send</param>
/// <param name="CompleteMethod">Complete listener (operation status, error message, return data)</param>
public static void PostRequest(string url, string jsonData, UnityAction<OperationStatus, string, string> CompleteMethod)
```
Here is a simple example on how to get the gas cost for a transaction before submitting it to the blockchain:

```C#
//construct the url
string url = "https://devnet-gateway.elrond.com/transaction/cost";

//construct the params as a json string
string json = "{" +
              "\"nonce\":0," +
              "\"sender\":\"erd1lgp3ezf2wfkejnu0sm5y9g4x3ad05gr8lfc0g69vvdwwj0wjv0gscv2w4s\"," +
              "\"receiver\":\"erd1jza9qqw0l24svfmm2u8wj24gdf84hksd5xrctk0s0a36leyqptgs5whlhf\"," +
              "\"value\":\"1000000000000000\"," +
              "\"gasPrice\":1000000000," +
              "\"gasLimit\":89000," +
              "\"data\":\"WW91IHNlZSB0aGlzPw==\"," +
              "\"chainId\":\"D\"," +
              "\"version\":1," + "\"signature\":\"72ddcb105778051ea2a6f92b3869e2110d50f708708a2a3fe842014c062152c8aff78dae39868d97d25831915d3c60f4acfc749dfa8bdfa395f3769d2e231a05\"" +
              "}";

//Make the Post request 
ElrondUnityTools.Manager.PostRequest(url, json, CompleteMethod);

//receive the result inside Complete Method
private void CompleteMethod(ElrondUnityTools.OperationStatus operationStatus, string message, string resultJson)
{
      if(operationStatus == ElrondUnityTools.OperationStatus.Complete)
      {
            Debug.Log(resultJson);
      }
      else
      {
            Debug.LogError(message + " " + resultJson);
      }
}
```

The result will always be a json file. In this case it looks like this:
```C#
{"data":{"txGasUnits":69500,"returnMessage":"","smartContractResults":null},"error":"","code":"successful"}
```

***
### Disconnect
Close the connection with the wallet
```C# 
public static void Disconnect()
```
Usage example:
```C# 
ElrondUnityTools.Manager.Disconnect();
```
