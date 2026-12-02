---
author: jdeweyMSFT
title: "PartyLocalDevice"
description: Represents the local device.
ms.author: jdewey
ms.topic: reference
ms.service: azure-playfab
ms.date: 04/22/2022
---

# PartyLocalDevice  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/networking/reference/classes/PartyLocalDevice/partylocaldevice)

Represents the local device.  

## Syntax  
  
```cpp  
class PartyLocalDevice : public PartyDevice  
```  
  
## Public Methods  
  
| Name | Description |  
| --- | --- |  
| [CreateChatControl](methods/partylocaldevice_createchatcontrol.md) | Queues an asynchronous operation to create a local chat control for the specified user. |  
| [DestroyChatControl](methods/partylocaldevice_destroychatcontrol.md) | Queues an asynchronous operation to destroy a local chat control. |  

  
  
## Requirements  
  
**Header:** Party.h
  
## See also  
[Party members](../../party_members.md)  
[PartyDevice](../PartyDevice/partydevice.md)  
[PartyManager::GetLocalDevice](../PartyManager/methods/partymanager_getlocaldevice.md)
  
  
  
