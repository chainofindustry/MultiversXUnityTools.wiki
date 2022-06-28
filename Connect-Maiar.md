## Connect Maiar Instructions

### Overview
This section is a step by step guide to connect an Elrond wallet to a Unity app using the Maiar app.

1. **Network Configuration**

First step is to select the network to use: Devnet, Testnet or Mainnet and the APIs.

This is done inside [Constants.cs](https://github.com/chainofindustry/ElrondUnityDevelopmentTools/blob/main/Assets/ElrondUnityTools/Scripts/Constants.cs) file
```C#
//ElrondNetwork setup
public const Erdcsharp.Configuration.Network networkType = Erdcsharp.Configuration.Network.DevNet;

//API for POST a signed transaction
public const string transactionPostAPI = "https://devnet-api.elrond.com/transactions";
        
//API to check transaction status
//{txHash} will be replace at runtime with the actual transaction hash 
public const string transactionStatusAPI = "https://devnet-api.elrond.com/transactions/{txHash}?fields=status";
```
Available APIs from Elrond
```C#
Devnet: https://devnet-api.elrond.com/
Testnet: https://testnet-api.elrond.com/
Mainnet: https://api.elrond.com/
```  

**TODO** Automatically select the APIs based on networkType enum

2. **App Display properties inside Maiar**
 
This is also done inside [Constants.cs](https://github.com/chainofindustry/ElrondUnityDevelopmentTools/blob/main/Assets/ElrondUnityTools/Scripts/Constants.cs) file

```C#
public const string appDescription = "You are using Chain of Industry test login";
public const string appIcon = "https://vilas.edu.vn/wp-content/uploads/2019/07/SCSS-7-Icon2-150x150.png";
public const string appName = "Chain of Industry";
public const string appWebsite= "http://chainofindustry.com/";
```