---
author: jasonsandlin
title: "PFSegmentsServerGetAllSegmentsAsync"
description: "Retrieves an array of player segment definitions. Results from this can be used in subsequent API calls such as ExportPlayersInSegment which requires a Segment ID. While segment names can change the ID for that segment will not change."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFSegmentsServerGetAllSegmentsAsync  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfsegments/functions/pfsegmentsservergetallsegmentsasync)

Retrieves an array of player segment definitions. Results from this can be used in subsequent API calls such as ExportPlayersInSegment which requires a Segment ID. While segment names can change the ID for that segment will not change.  

## Syntax  
  
```cpp
HRESULT PFSegmentsServerGetAllSegmentsAsync(  
    PFEntityHandle titleEntityHandle,  
    XAsyncBlock* async  
)  
```  
  
### Parameters  
  
**`titleEntityHandle`** &nbsp; PFEntityHandle  
  
PFEntityHandle for a title Entity obtained using PFAuthenticationGetEntityWithSecretKeyAsync.  
  
**`async`** &nbsp; XAsyncBlock*  
*_Inout_*  
  
XAsyncBlock for the async operation.  
  
  
### Return value
Type: HRESULT
  
Result code for this API operation.
  
## Remarks  
  
This API is available on Windows, Linux, and macOS. Request has no paramaters. See also ServerExportPlayersInSegmentAsync, ServerGetSegmentExportAsync. When the asynchronous task is complete, call [PFSegmentsServerGetAllSegmentsGetResultSize](pfsegmentsservergetallsegmentsgetresultsize.md) and [PFSegmentsServerGetAllSegmentsGetResult](pfsegmentsservergetallsegmentsgetresult.md) to get the result.
  
## Requirements  
  
**Header:** PFSegments.h
  
## See also  
[PFSegments members](../pfsegments_members.md)  

  
  
