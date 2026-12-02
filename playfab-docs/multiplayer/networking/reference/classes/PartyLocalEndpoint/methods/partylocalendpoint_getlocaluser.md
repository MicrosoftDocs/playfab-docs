---
author: jdeweyMSFT
title: "PartyLocalEndpoint::GetLocalUser"
description: Gets the local user associated with this local endpoint.
ms.author: jdewey
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/08/2019
---

# PartyLocalEndpoint::GetLocalUser  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/networking/reference/classes/PartyLocalEndpoint/methods/partylocalendpoint_getlocaluser)

Gets the local user associated with this local endpoint.  

## Syntax  
  
```cpp
PartyError GetLocalUser(  
    PartyLocalUser** localUser  
)  
```  
  
### Parameters  
  
**`localUser`** &nbsp; [PartyLocalUser**](../../PartyLocalUser/partylocaluser.md)  
*library-allocated output, may return nullptr*  
  
The output local user associated with this local endpoint, or nullptr.  
  
  
### Return value  
PartyError
  
```c_partyErrorSuccess``` if the call succeeded or an error code otherwise. The human-readable form of the error code can be retrieved via [PartyManager::GetErrorMessage()](../../PartyManager/methods/partymanager_geterrormessage.md).
  
## Remarks  
  
If this endpoint isn't associated with a user, `localUser` is set to nullptr.
  
## Requirements  
  
**Header:** Party.h
  
## See also  
[PartyLocalEndpoint](../partylocalendpoint.md)  

  
  
