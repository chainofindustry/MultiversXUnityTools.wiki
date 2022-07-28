## Send ESDT Transaction Instructions

### Overview
This section shows you how to send an ESDT token transaction to the Maiar app for signing and broadcasting it on the blockchain. To be able to send transactions, a user needs to be already connected. See the [Connect Maiar](https://github.com/chainofindustry/ElrondUnityDevelopmentTools/wiki/Connect-Maiar) section on how to connect the user wallet.

### ESDT Token setup
To be able to send an ESDT token, first a token needs to be defined like bellow:  
Create a static variable of type ESDTToken and pass your token parameters inside constructor
```C#
public class SupportedESDTTokens
{
      public static ESDTToken USDC = new ESDTToken("USDC", "USDC-8d4068", 6);
      public static ESDTToken WEB = new ESDTToken("WEB", "WEB-5d08be", 18);
}
```
The constructor parameters are the following:
```C#
/// <summary>
/// ESDT Constructor
/// </summary>
/// <param name="name">Name of ESDT toke, used only for display purpose</param>
/// <param name="identifier">The identifier as used on blockchain(Name+numeric value)</param>
/// <param name="decimals">number of decimals</param>
public ESDTToken(string name, string identifier, int decimals)
{
      this.name = name;
      this.identifier = identifier;
      this.decimals = decimals;
}
``` 

The parameters can be found inside Elrond Explorer:
![ESDT Params](https://gleygames.com/blockchain/ESDTparams.jpg)

To send an ESDT transaction this API method will be used:  
```C#
/// <summary>
/// Send an ESDT transaction for signing to the Maiar wallet. After the signing the transaction will be automatically broadcasted to the blockchain 
/// </summary>
/// <param name="destinationAddress">The erd address of the receiver</param>
/// <param name="token">Token to send</param>
/// <param name="amount">Amount of token to send(in decimals)</param>
/// <param name="TransactionStatus">Callback to track the status of the transaction. At complete, the message will be the transaction hash</param>
public static void SendESDTTransaction(string destinationAddress, ESDTToken token, string amount, UnityAction<OperationStatus, string> TransactionStatus)
```

To be more clear here is a usage example:  
```C#
private string defaultAddress = "erd1jza9qqw0l24svfmm2u8wj24gdf84hksd5xrctk0s0a36leyqptgs5whlhf"; //address to send the transaction
private double USDCValue = 0.001;

//method connected to a button
public void SendTransaction()
{
      ElrondUnityTools.Manager.SendESDTTransaction(defaultAddress, ElrondUnityTools.SupportedESDTTokens.USDC, USDCValue.ToString(), SigningStatusListener);
}

/// <summary>
/// Track the status of the signing transaction
/// </summary>
/// <param name="operationStatus"></param>
/// <param name="message">if the operation status is complete, the message is the txHash</param>
private void SigningStatusListener(ElrondUnityTools.OperationStatus operationStatus, string message)
{
    if (operationStatus == ElrondUnityTools.OperationStatus.Complete)
    {
        // store the transaction hash for later use
        txHash = message;
        //check the status of the transaction. More details in Check Transaction Status section
        ElrondUnityTools.Manager.CheckTransactionStatus(txHash, BlockchainTransactionListener, 6);
    }
    if (operationStatus == ElrondUnityTools.OperationStatus.Error)
    {
        //do something
    }
}

```
After SendTransaction is called, the Maiar app will receive a notification to sign the transaction. If the user decides to approve the transaction, the signature will be automatically applied, and the transaction will be sent automatically to Elrond Blockchain for processing. In this case, an **operationStatus** of **Complete** will be received.
If the user declines to sign or an error occurs, an **operationStatus** of **Error** will be received.

This concludes the send ESDT transaction Unity tutorial.

Recommended next: [Send NFT Transaction](https://github.com/chainofindustry/ElrondUnityDevelopmentTools/wiki/Send-NFT-Transaction)

