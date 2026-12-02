---
author: jdeweyMSFT
title: "PartyChatControl::GetDevice"
description: Returns the device this chat control is associated with.
ms.author: jdewey
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/08/2019
---

# PartyChatControl::GetDevice  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/networking/reference/classes/PartyChatControl/methods/partychatcontrol_getdevice)

Returns the device this chat control is associated with.  

## Syntax  
  
```cpp
PartyError GetDevice(  
    PartyDevice** device  
)  
```  
  
### Parameters  
  
**`device`** &nbsp; [PartyDevice**](../../PartyDevice/partydevice.md)  
*library-allocated output*  
  
The output device this chat control is associated with.  
  
  
### Return value  
PartyError
  
```c_partyErrorSuccess``` if the call succeeded or an error code otherwise. The human-readable form of the error code can be retrieved via [PartyManager::GetErrorMessage()](../../PartyManager/methods/partymanager_geterrormessage.md).
  
  
## Requirements  
  
**Header:** Party.h
  
## See also  
[PartyChatControl](../partychatcontrol.md)  

  
  
