---
author: jdeweyMSFT
title: "PartyNetworkDescriptorChangedStateChange"
description: "Information specific to the *NetworkDescriptorChanged* type of state change."
ms.author: jdewey
ms.topic: reference
ms.service: azure-playfab
ms.date: 04/21/2022
---

# PartyNetworkDescriptorChangedStateChange  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/networking/reference/structs/partynetworkdescriptorchangedstatechange)

Information specific to the *NetworkDescriptorChanged* type of state change.  

## Syntax  
  
```cpp
struct PartyNetworkDescriptorChangedStateChange : PartyStateChange {  
    PartyNetwork* network;  
}  
```
  
### Members  
  
**`network`** &nbsp; [PartyNetwork](../classes/PartyNetwork/partynetwork.md)*  
  
The network where the network descriptor changed.
  
## Remarks  
  
This state change is generated when the network descriptor of a network changes due to migration from one server to another. Use [PartyNetwork::GetNetworkDescriptor()](../classes/PartyNetwork/methods/partynetwork_getnetworkdescriptor.md) to get the new network descriptor. The old network descriptor is no longer guaranteed to be usable for connecting to the network, so any outstanding external references to the old network descriptor (such as invitations sent over a social network) should be updated.
  
## Requirements  
  
**Header:** Party.h
  
## See also  
[Party members](../party_members.md)  
[PartyNetwork::GetNetworkDescriptor](../classes/PartyNetwork/methods/partynetwork_getnetworkdescriptor.md)
  
  
