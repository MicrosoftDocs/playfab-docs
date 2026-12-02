---
author: jdeweyMSFT
title: "PartyNetworkConfigurationMadeAvailableStateChange"
description: "Information specific to the *NetworkConfigurationMadeAvailable* type of state change."
ms.author: jdewey
ms.topic: reference
ms.service: azure-playfab
ms.date: 04/21/2022
---

# PartyNetworkConfigurationMadeAvailableStateChange  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/networking/reference/structs/partynetworkconfigurationmadeavailablestatechange)

Information specific to the *NetworkConfigurationMadeAvailable* type of state change.  

## Syntax  
  
```cpp
struct PartyNetworkConfigurationMadeAvailableStateChange : PartyStateChange {  
    PartyNetwork* network;  
    PartyNetworkConfiguration* networkConfiguration;  
}  
```
  
### Members  
  
**`network`** &nbsp; [PartyNetwork](../classes/PartyNetwork/partynetwork.md)*  
  
The network where the network configuration was made available.
  
**`networkConfiguration`** &nbsp; [PartyNetworkConfiguration](partynetworkconfiguration.md)*  
  
The newly available network configuration.
  
  
## Requirements  
  
**Header:** Party.h
  
## See also  
[Party members](../party_members.md)  
[PartyNetwork::GetNetworkConfiguration](../classes/PartyNetwork/methods/partynetwork_getnetworkconfiguration.md)
  
  
