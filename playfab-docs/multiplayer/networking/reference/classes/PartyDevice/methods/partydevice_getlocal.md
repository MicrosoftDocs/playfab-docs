---
author: jdeweyMSFT
title: "PartyDevice::GetLocal"
description: Gets the [PartyLocalDevice](../../PartyLocalDevice/partylocaldevice.md) version of this device.
ms.author: jdewey
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/08/2019
---

# PartyDevice::GetLocal  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/networking/reference/classes/PartyDevice/methods/partydevice_getlocal)

Gets the [PartyLocalDevice](../../PartyLocalDevice/partylocaldevice.md) version of this device.  

## Syntax  
  
```cpp
PartyError GetLocal(  
    PartyLocalDevice** localDevice  
)  
```  
  
### Parameters  
  
**`localDevice`** &nbsp; [PartyLocalDevice**](../../PartyLocalDevice/partylocaldevice.md)  
*library-allocated output, may return nullptr*  
  
The output local version of this device object, or nullptr if this is not a local device.  
  
  
### Return value  
PartyError
  
```c_partyErrorSuccess``` if the call succeeded or an error code otherwise. The human-readable form of the error code can be retrieved via [PartyManager::GetErrorMessage()](../../PartyManager/methods/partymanager_geterrormessage.md).
  
  
## Requirements  
  
**Header:** Party.h
  
## See also  
[PartyDevice](../partydevice.md)  

  
  
