---
author: jasonsandlin
title: "PFMultiplayerServerListQosServersForTitleAsync"
description: "Lists quality of service servers for the title. By default, servers are only returned for regions where a Multiplayer Servers build has been deployed."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFMultiplayerServerListQosServersForTitleAsync  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfmultiplayerserver/functions/pfmultiplayerserverlistqosserversfortitleasync)

Lists quality of service servers for the title. By default, servers are only returned for regions where a Multiplayer Servers build has been deployed.  

## Syntax  
  
```cpp
HRESULT PFMultiplayerServerListQosServersForTitleAsync(  
    PFEntityHandle entityHandle,  
    const PFMultiplayerServerListQosServersForTitleRequest* request,  
    XAsyncBlock* async  
)  
```  
  
### Parameters  
  
**`entityHandle`** &nbsp; PFEntityHandle  
  
PFEntityHandle to use for authentication.  
  
**`request`** &nbsp; [PFMultiplayerServerListQosServersForTitleRequest*](../../pfmultiplayerservertypes/structs/pfmultiplayerserverlistqosserversfortitlerequest.md)  
  
Populated request object.  
  
**`async`** &nbsp; XAsyncBlock*  
*_Inout_*  
  
XAsyncBlock for the async operation.  
  
  
### Return value
Type: HRESULT
  
Result code for this API operation.
  
## Remarks  
  
This API is available on all platforms. Returns a list of quality of service servers for a title. When the asynchronous task is complete, call [PFMultiplayerServerListQosServersForTitleGetResultSize](pfmultiplayerserverlistqosserversfortitlegetresultsize.md) and [PFMultiplayerServerListQosServersForTitleGetResult](pfmultiplayerserverlistqosserversfortitlegetresult.md) to get the result.
  
## Requirements  
  
**Header:** PFMultiplayerServer.h
  
## See also  
[PFMultiplayerServer members](../pfmultiplayerserver_members.md)  

  
  
