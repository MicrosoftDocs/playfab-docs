---
author: jasonsandlin
title: "PFStatisticsDeleteStatisticsAsync"
description: "Delete statistics on an entity profile. This will remove all rankings from associated leaderboards."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 08/20/2026
---

# PFStatisticsDeleteStatisticsAsync  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfstatistics/functions/pfstatisticsdeletestatisticsasync)

Delete statistics on an entity profile. This will remove all rankings from associated leaderboards.  

## Syntax  
  
```cpp
HRESULT PFStatisticsDeleteStatisticsAsync(  
    PFEntityHandle entityHandle,  
    const PFStatisticsDeleteStatisticsRequest* request,  
    XAsyncBlock* async  
)  
```  
  
### Parameters  
  
**`entityHandle`** &nbsp; PFEntityHandle  
  
PFEntityHandle to use for authentication.  
  
**`request`** &nbsp; [PFStatisticsDeleteStatisticsRequest*](../../pfstatisticstypes/structs/pfstatisticsdeletestatisticsrequest.md)  
  
Populated request object.  
  
**`async`** &nbsp; XAsyncBlock*  
*_Inout_*  
  
XAsyncBlock for the async operation.  
  
  
### Return value
Type: HRESULT
  
Result code for this API operation.
  
## Remarks  
  
This API is available on all platforms. See also StatisticUpdateStatisticsAsync. When the asynchronous task is complete, call [PFStatisticsDeleteStatisticsGetResultSize](pfstatisticsdeletestatisticsgetresultsize.md) and [PFStatisticsDeleteStatisticsGetResult](pfstatisticsdeletestatisticsgetresult.md) to get the result.
  
## Requirements  
  
**Header:** PFStatistics.h
  
## See also  
[PFStatistics members](../pfstatistics_members.md)  

  
  
