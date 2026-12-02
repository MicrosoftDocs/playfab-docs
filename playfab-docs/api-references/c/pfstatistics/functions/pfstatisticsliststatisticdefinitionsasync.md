---
author: jasonsandlin
title: "PFStatisticsListStatisticDefinitionsAsync"
description: "Get all current statistic definitions information"
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 08/20/2026
---

# PFStatisticsListStatisticDefinitionsAsync  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfstatistics/functions/pfstatisticsliststatisticdefinitionsasync)

Get all current statistic definitions information  

## Syntax  
  
```cpp
HRESULT PFStatisticsListStatisticDefinitionsAsync(  
    PFEntityHandle entityHandle,  
    const PFStatisticsListStatisticDefinitionsRequest* request,  
    XAsyncBlock* async  
)  
```  
  
### Parameters  
  
**`entityHandle`** &nbsp; PFEntityHandle  
  
PFEntityHandle to use for authentication.  
  
**`request`** &nbsp; [PFStatisticsListStatisticDefinitionsRequest*](../../pfstatisticstypes/structs/pfstatisticsliststatisticdefinitionsrequest.md)  
  
Populated request object.  
  
**`async`** &nbsp; XAsyncBlock*  
*_Inout_*  
  
XAsyncBlock for the async operation.  
  
  
### Return value
Type: HRESULT
  
Result code for this API operation.
  
## Remarks  
  
This API is available on Windows, Linux, and macOS. See also StatisticCreateStatisticDefinitionAsync, StatisticDeleteStatisticDefinitionAsync. When the asynchronous task is complete, call [PFStatisticsListStatisticDefinitionsGetResultSize](pfstatisticsliststatisticdefinitionsgetresultsize.md) and [PFStatisticsListStatisticDefinitionsGetResult](pfstatisticsliststatisticdefinitionsgetresult.md) to get the result.
  
## Requirements  
  
**Header:** PFStatistics.h
  
## See also  
[PFStatistics members](../pfstatistics_members.md)  

  
  
