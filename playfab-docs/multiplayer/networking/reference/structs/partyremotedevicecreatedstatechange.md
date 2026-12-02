---
author: jdeweyMSFT
title: "PartyRemoteDeviceCreatedStateChange"
description: "Information specific to the *RemoteDeviceCreated* type of state change."
ms.author: jdewey
ms.topic: reference
ms.service: azure-playfab
ms.date: 04/21/2022
---

# PartyRemoteDeviceCreatedStateChange  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/networking/reference/structs/partyremotedevicecreatedstatechange)

Information specific to the *RemoteDeviceCreated* type of state change.  

## Syntax  
  
```cpp
struct PartyRemoteDeviceCreatedStateChange : PartyStateChange {  
    PartyDevice* device;  
}  
```
  
### Members  
  
**`device`** &nbsp; [PartyDevice](../classes/PartyDevice/partydevice.md)*  
  
The device that was created.
  
## Remarks  
  
This state change indicates that the device was just created.
  
## Requirements  
  
**Header:** Party.h
  
## See also  
[Party members](../party_members.md)  

  
  
