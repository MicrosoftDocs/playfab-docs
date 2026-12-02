---
author: jasonsandlin
title: "PFLeaderboardsGetLeaderboardForEntitiesAsync"
description: "Get the leaderboard limited to a set of entities."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 08/20/2026
---

# PFLeaderboardsGetLeaderboardForEntitiesAsync  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfleaderboards/functions/pfleaderboardsgetleaderboardforentitiesasync)

Get the leaderboard limited to a set of entities.  

## Syntax  
  
```cpp
HRESULT PFLeaderboardsGetLeaderboardForEntitiesAsync(  
    PFEntityHandle entityHandle,  
    const PFLeaderboardsGetLeaderboardForEntitiesRequest* request,  
    XAsyncBlock* async  
)  
```  
  
### Parameters  
  
**`entityHandle`** &nbsp; PFEntityHandle  
  
PFEntityHandle to use for authentication.  
  
**`request`** &nbsp; [PFLeaderboardsGetLeaderboardForEntitiesRequest*](../../pfleaderboardstypes/structs/pfleaderboardsgetleaderboardforentitiesrequest.md)  
  
Populated request object.  
  
**`async`** &nbsp; XAsyncBlock*  
*_Inout_*  
  
XAsyncBlock for the async operation.  
  
  
### Return value
Type: HRESULT
  
Result code for this API operation.
  
## Remarks  
  
This API is available on Windows, Linux, and macOS. When the asynchronous task is complete, call [PFLeaderboardsGetLeaderboardForEntitiesGetResultSize](pfleaderboardsgetleaderboardforentitiesgetresultsize.md) and [PFLeaderboardsGetLeaderboardForEntitiesGetResult](pfleaderboardsgetleaderboardforentitiesgetresult.md) to get the result.
  
## Requirements  
  
**Header:** PFLeaderboards.h
  
## See also  
[PFLeaderboards members](../pfleaderboards_members.md)  

  
  
