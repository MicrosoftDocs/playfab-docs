---
author: jdeweyMSFT
title: "PartyEndpoint::GetLocal"
description: Gets the [PartyLocalEndpoint](../../PartyLocalEndpoint/partylocalendpoint.md) version of this endpoint.
ms.author: jdewey
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/08/2019
---

# PartyEndpoint::GetLocal  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/networking/reference/classes/PartyEndpoint/methods/partyendpoint_getlocal)

Gets the [PartyLocalEndpoint](../../PartyLocalEndpoint/partylocalendpoint.md) version of this endpoint.  

## Syntax  
  
```cpp
PartyError GetLocal(  
    PartyLocalEndpoint** localEndpoint  
)  
```  
  
### Parameters  
  
**`localEndpoint`** &nbsp; [PartyLocalEndpoint**](../../PartyLocalEndpoint/partylocalendpoint.md)  
*library-allocated output, may return nullptr*  
  
The output local version of this endpoint object, or nullptr if this is not a local endpoint.  
  
  
### Return value  
PartyError
  
```c_partyErrorSuccess``` if the call succeeded or an error code otherwise. The human-readable form of the error code can be retrieved via [PartyManager::GetErrorMessage()](../../PartyManager/methods/partymanager_geterrormessage.md).
  
  
## Requirements  
  
**Header:** Party.h
  
## See also  
[PartyEndpoint](../partyendpoint.md)  

  
  
