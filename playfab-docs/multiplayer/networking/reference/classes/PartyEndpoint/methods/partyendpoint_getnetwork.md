---
author: jdeweyMSFT
title: "PartyEndpoint::GetNetwork"
description: Gets the network associated with this endpoint.
ms.author: jdewey
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/08/2019
---

# PartyEndpoint::GetNetwork  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/networking/reference/classes/PartyEndpoint/methods/partyendpoint_getnetwork)

Gets the network associated with this endpoint.  

## Syntax  
  
```cpp
PartyError GetNetwork(  
    PartyNetwork** network  
)  
```  
  
### Parameters  
  
**`network`** &nbsp; [PartyNetwork**](../../PartyNetwork/partynetwork.md)  
*library-allocated output*  
  
The output network associated with this endpoint.  
  
  
### Return value  
PartyError
  
```c_partyErrorSuccess``` if the call succeeded or an error code otherwise. The human-readable form of the error code can be retrieved via [PartyManager::GetErrorMessage()](../../PartyManager/methods/partymanager_geterrormessage.md).
  
  
## Requirements  
  
**Header:** Party.h
  
## See also  
[PartyEndpoint](../partyendpoint.md)  

  
  
