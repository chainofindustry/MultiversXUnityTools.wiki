## Interacting with Smart Contracts Instructions

### Overview
This section shows you how interact with Smart Contracts (SC) on Elrond Blockchain.To interact with a SC a user needs to be already connected. See the [Connect Maiar](https://github.com/chainofindustry/ElrondUnityDevelopmentTools/wiki/Connect-Maiar) section on how to connect the user wallet.

### SC example
For example purpose the following Adder SC will be used:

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

A SC has 3 main mathod types:  

**#[init]** Called automatically when SC is first deployed.  
**#[view(methodName)]** used to query SC values. These methods do not require a transaction to call, usually they offer information about SC status and values stored.  
**#[endpont]** SC execution methods, can be only called inside a transaction.  

### Query a Smart Contract
To get any information about SC a query needs to be performed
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
Inside the QueryComplete method all the info related to the current query will be received. For a complete list of received info please check SCData class inside [QueryResponse.cs](https://github.com/chainofindustry/ElrondUnityDevelopmentTools/blob/main/Assets/ElrondUnityTools/Scripts/Json/QueryResponse.cs)

To be more clear here is a full example usage:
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

Check: [All API Methods](https://github.com/chainofindustry/ElrondUnityDevelopmentTools/wiki/All-API-Methods) 