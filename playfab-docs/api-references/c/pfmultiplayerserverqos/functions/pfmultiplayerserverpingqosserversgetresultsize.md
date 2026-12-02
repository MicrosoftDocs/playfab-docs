---
author: jasonsandlin
title: "PFMultiplayerServerPingQosServersGetResultSize"
description: "Get the size in bytes needed to store the result of a PFMultiplayerServerPingQosServersAsync call."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 10/06/2026
---

# PFMultiplayerServerPingQosServersGetResultSize  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfmultiplayerserverqos/functions/pfmultiplayerserverpingqosserversgetresultsize)

Get the size in bytes needed to store the result of a PFMultiplayerServerPingQosServersAsync call.  

## Syntax  
  
```cpp
HRESULT PFMultiplayerServerPingQosServersGetResultSize(  
    XAsyncBlock* async,  
    size_t* bufferSize  
)  
```  
  
### Parameters  
  
**`async`** &nbsp; XAsyncBlock*  
*_Inout_*  
  
XAsyncBlock for the async operation.  
  
**`bufferSize`** &nbsp; size_t*  
*output*  
  
The buffer size in bytes required for the result.  
  
  
### Return value
Type: HRESULT
  
Result code for this API operation.
  
  
## Requirements  
  
**Header:** PFMultiplayerServerQoS.h
  
## See also  
[PFMultiplayerServerQoS members](../pfmultiplayerserverqos_members.md)  

  
  
