---
author: jasonsandlin
title: "PFSegmentsServerGetPlayerSegmentsAsync"
description: "List all segments that a player currently belongs to at this moment in time."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: "11/13/2026"
---

# PFSegmentsServerGetPlayerSegmentsAsync  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfsegments/functions/pfsegmentsservergetplayersegmentsasync)

List all segments that a player currently belongs to at this moment in time.  

## Syntax  
  
```cpp
HRESULT PFSegmentsServerGetPlayerSegmentsAsync(  
    PFEntityHandle titleEntityHandle,  
    const PFSegmentsGetPlayersSegmentsRequest* request,  
    XAsyncBlock* async  
)  
```  
  
### Parameters  
  
**`titleEntityHandle`** &nbsp; PFEntityHandle  
  
PFEntityHandle for a title Entity obtained using PFAuthenticationGetEntityWithSecretKeyAsync.  
  
**`request`** &nbsp; [PFSegmentsGetPlayersSegmentsRequest*](../../pfsegmentstypes/structs/pfsegmentsgetplayerssegmentsrequest.md)  
  
Populated request object.  
  
**`async`** &nbsp; XAsyncBlock*  
*_Inout_*  
  
XAsyncBlock for the async operation.  
  
  
### Return value
Type: HRESULT
  
Result code for this API operation.
  
## Remarks  
  
This API is available on Windows, Linux, and macOS. See also [PFSegmentsServerGetAllSegmentsAsync](pfsegmentsservergetallsegmentsasync.md). When the asynchronous task is complete, call [PFSegmentsServerGetPlayerSegmentsGetResultSize](pfsegmentsservergetplayersegmentsgetresultsize.md) and [PFSegmentsServerGetPlayerSegmentsGetResult](pfsegmentsservergetplayersegmentsgetresult.md) to get the result.
  
## Requirements  
  
**Header:** PFSegments.h
  
## See also  
[PFSegments members](../pfsegments_members.md)  

  
  
