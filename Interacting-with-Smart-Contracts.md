## Interacting with Smart Contracts Instructions

### Overview
This section shows you how to interact with Smart Contracts (SC) on Elrond Blockchain. To interact with a SC, a user needs to be already connected. See the [Connect Maiar](https://github.com/chainofindustry/ElrondUnityDevelopmentTools/wiki/Connect-Maiar) section on how to connect the user wallet.

### SC example
For example purpose the following Adder SC is used:

```Rust
#![no_std]

elrond_wasm::imports!();

/// One of the simplest smart contracts possible,
/// it holds a single variable in storage, which anyone can increment.
#[elrond_wasm::derive::contract]
pub trait Adder 
{
    #[init]
    fn init(&self, initial_value: BigUint) 
    {
        self.sum().set(initial_value);
    }

    #[view(getSum)]
    #[storage_mapper("sum")]
    fn sum(&self) -> SingleValueMapper<BigUint>;

    /// Add desired amount to the storage variable.
    #[endpoint]
    fn add(&self, value: BigUint) 
    {
        self.sum().update(|sum| *sum += value);
    }
}
```
The contract needs to be published on Elrond Network, and you can get its address from Elrond Explorer 

A SC has 3 main methods types:  

**#[init]** Called automatically when SC is first deployed.  
**#[view(methodName)]** Used to query SC values. These methods do not require a transaction to call. They usually offer information about SC status and values stored.  
**#[endpont]** SC execution methods. They can only be called inside a transaction.  

### Query a Smart Contract
To get any information about SC, a query needs to be performed
```C#
/// <summary>
/// Make a smart contract query
/// </summary>
/// <param name="scAddress">The address of the smart contract</param>
/// <param name="methodName">The method to call</param>
/// <param name="args">The list of arguments</param>
/// <param name="QueryComplete">Callback to get the result of the query after finished</param>
public static void MakeSCQuery(string scAddress, string methodName, string[] args, UnityAction<OperationStatus, string, SCData> QueryComplete)
{
      ConnectionManager.Instance.MakeSCQuery(scAddress, methodName, args, QueryComplete);
}
```
Inside the QueryComplete method all the inforomation related to the current query will be received. For a complete list of received info, please check SCData class inside [QueryResponse.cs](https://github.com/chainofindustry/ElrondUnityDevelopmentTools/blob/main/Assets/ElrondUnityTools/Scripts/Json/QueryResponse.cs)

To be more clear, here is a full example of usage:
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

### Call a Smart Contract Method
A Smart Contract method call will execute a code inside the Smart Contract. The data payload of the transaction delivers these calls to the blockchain so it needs to be signed by the user. From Unity, a SC call looks like this:
```C#
/// <summary>
/// Call a smart contract method
/// </summary>
/// <param name="scAddress">The address of the smart contract</param>
/// <param name="methodName">The method to call</param>
/// <param name="gas">The gas required to execute the called SC method</param>
/// <param name="CallStatus">Callback to get the result of the call</param>
/// <param name="args">The list of arguments, can be numeric or string</param>
public static void CallSCMethod(string scAddress, string methodName, long gas, UnityAction<OperationStatus, string> CallStatus, params object[] args)

```
A smart contract call works exactly like a simple transaction that, on success, results in contract execution.  
For more details, here is a full example of calling the 'add' method from the example contract, adding 10 to the final sum. Around 1500000 gas units are needed to execute that method. See [Gas Cost page](https://github.com/chainofindustry/ElrondUnityDevelopmentTools/wiki/Gas-Cost) for more details on what gas is and how to determine the required value.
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

After CallSCMethod is called, the Maiar app receives a notification to sign the transaction. If the user approves the transaction, the signature will be automatically applied, and the transaction will be sent to the Elrond Blockchain for processing. In this case, an operationStatus of Complete is received. If the user declines to sign or an error occurs, an operationStatus of Error is received.

With these two methods, you are able to interact with any SC from the Elrond Blockchain. You just need to input the parameters accordingly.  
  
This concludes the blockchain interaction section.  

Check: [All API Methods](https://github.com/chainofindustry/ElrondUnityDevelopmentTools/wiki/All-API-Methods) 