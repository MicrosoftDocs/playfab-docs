---
author: jdeweyMSFT
title: "PartyRemoteDeviceJoinedNetworkStateChange"
description: "Information specific to the *RemoteDeviceJoinedNetwork* type of state change."
ms.author: jdewey
ms.topic: reference
ms.service: azure-playfab
ms.date: 04/21/2022
---

# PartyRemoteDeviceJoinedNetworkStateChange  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/networking/reference/structs/partyremotedevicejoinednetworkstatechange)

Information specific to the *RemoteDeviceJoinedNetwork* type of state change.  

## Syntax  
  
```cpp
struct PartyRemoteDeviceJoinedNetworkStateChange : PartyStateChange {  
    PartyDevice* device;  
    PartyNetwork* network;  
}  
```
  
### Members  
  
**`device`** &nbsp; [PartyDevice](../classes/PartyDevice/partydevice.md)*  
  
The device that joined.
  
**`network`** &nbsp; [PartyNetwork](../classes/PartyNetwork/partynetwork.md)*  
  
The network that was joined.
  
## Remarks  
  
This state change indicates that the device has just joined the network.
  
## Requirements  
  
**Header:** Party.h
  
## See also  
[Party members](../party_members.md)  

  
  
