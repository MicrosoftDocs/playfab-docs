---
author: jdeweyMSFT
title: "PartyManager::GetLocalDevice"
description: Gets the local device.
ms.author: jdewey
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/08/2019
---

# PartyManager::GetLocalDevice  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/networking/reference/classes/PartyManager/methods/partymanager_getlocaldevice)

Gets the local device.  

## Syntax  
  
```cpp
PartyError GetLocalDevice(  
    PartyLocalDevice** localDevice  
)  
```  
  
### Parameters  
  
**`localDevice`** &nbsp; [PartyLocalDevice**](../../PartyLocalDevice/partylocaldevice.md)  
*library-allocated output*  
  
The output local device.  
  
  
### Return value  
PartyError
  
```c_partyErrorSuccess``` if the call succeeded or an error code otherwise. The human-readable form of the error code can be retrieved via [GetErrorMessage()](partymanager_geterrormessage.md).
  
## Remarks  
  
The local device represents the physical device on which the title is executing, such as an Xbox One or PC. Once the library is initialized, this method will always succeed in returning a local device. The local device will also appear in the device list of any network to which the local device has connected via [ConnectToNetwork()](partymanager_connecttonetwork.md).
  
## Requirements  
  
**Header:** Party.h
  
## See also  
[PartyManager](../partymanager.md)  

  
  
