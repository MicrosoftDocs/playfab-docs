---
author: jdeweyMSFT
title: "PartyDevice"
description: Represents a device across networks.
ms.author: jdewey
ms.topic: reference
ms.service: azure-playfab
ms.date: 04/22/2022
---

# PartyDevice  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/networking/reference/classes/PartyDevice/partydevice)

Represents a device across networks.  

## Syntax  
  
```cpp  
class PartyDevice  
```  
  
## Public Methods  
  
| Name | Description |  
| --- | --- |  
| [GetLocal](methods/partydevice_getlocal.md) | Gets the [PartyLocalDevice](../PartyLocalDevice/partylocaldevice.md) version of this device. |  
| [GetChatControls](methods/partydevice_getchatcontrols.md) | Gets the chat controls on this device. |  
| [GetCustomContext](methods/partydevice_getcustomcontext.md) | Retrieves the app's private, custom pointer-sized context value previously associated with this device object. |  
| [SetCustomContext](methods/partydevice_setcustomcontext.md) | Configures an optional, custom pointer-sized context value with this device object. |  

  
  
## Requirements  
  
**Header:** Party.h
  
## See also  
[Party members](../../party_members.md)  
[PartyLocalDevice](../PartyLocalDevice/partylocaldevice.md)
  
  
  
