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
**#[view(methodName)]** used to querry SC values. This methods do not require a transaction to call, usually they offer information about SC status and values stored.  
**#[endpont]** SC execution methods, can be only called inside a transaction.  

Check: [All API Methods](https://github.com/chainofindustry/ElrondUnityDevelopmentTools/wiki/All-API-Methods) 