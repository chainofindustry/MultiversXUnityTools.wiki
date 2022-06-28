## Connect Maiar Instructions

### Overview
This section is a step-by-step guide to connect an Elrond wallet to a Unity app using the Maiar app.

1. **Setup Network Configuration**

The first step is to select the network to use: Devnet, Testnet or Mainnet and the APIs.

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

***

2. **Setup app display properties inside Maiar**
 
This is also done inside [Constants.cs](https://github.com/chainofindustry/ElrondUnityDevelopmentTools/blob/main/Assets/ElrondUnityTools/Scripts/Constants.cs) file

```C#
public const string appDescription = "You are using Chain of Industry test login";
public const string appIcon = "https://vilas.edu.vn/wp-content/uploads/2019/07/SCSS-7-Icon2-150x150.png";
public const string appName = "Chain of Industry";
public const string appWebsite= "http://chainofindustry.com/";
```

This is the view from the Maiar login prompt:

![MaiarLogin](https://gleygames.com/blockchain/MaiarProperties.jpg)

***


3. **Create an image for QRCode**

This step is needed only if the Unity app does not run on a mobile device with the Maiar app already installed.

For the QR code to be displayed, an empty Image component needs to be created, as shown below. 

![QRCode](https://gleygames.com/blockchain/QRCode.PNG)

***

4. **Connect to Maiar**

Call the Connect method as shown bellow.
```C#
//qrImage is a reference of the image component created at 3
ElrondUnityTools.Manager.Connect(OnConnected, OnDisconnected, qrImage);

/// <summary>
/// Triggered when Maiar app connected
/// </summary>
/// <param name="connectedAccount">A class containing informations about the connected wallet</param>
private void OnConnected(AccountDto connectedAccount)
{
    //do what you want with the account information here
    RefreshAccount(connectedAccount);
}


/// <summary>
/// Triggered when wallet disconnected
/// </summary>
private void OnDisconnected()
{
    //do what you want when disconnected
    RefreshButtons();
}
``` 

After the Connect method is called, a web socket will be created to communicate with the Maiar app, and a QR code will be automatically generated on that blank image from point 3. After the QR code is scanned and the login is approved inside Maiar, the **OnConnected** callback will be triggered.


***
5. **Login on a mobile device**

The QR code cannot be scanned if the Maiar app is on the same device, so a method called Deep Linking needs to be used to communicate directly with the Maiar app.

After the Connect method from the previous point is called, from the Unity app, this method needs to be called to trigger the login prompt inside Maiar:
```C#
ElrondUnityTools.Manager.DeepLinkLogin();
``` 
This has the same result as the QR scanning method. After the login is approved inside Maiar, the **OnConnected** callback will be triggered.

***

6. **Disconnect**

To terminate the users active session simply call disconnect
```C#
ElrondUnityTools.Manager.Disconnect();
```  
This will trigger the **OnDisconnected** method and close the web socket. 


***
This concludes the wallet connect Unity tutorial.

Recommended next: [Send EGLD Transaction](https://github.com/chainofindustry/ElrondUnityDevelopmentTools/wiki/Send-EGLD-Transaction) 