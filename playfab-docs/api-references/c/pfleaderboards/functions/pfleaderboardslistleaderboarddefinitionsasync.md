---
author: jasonsandlin
title: "PFLeaderboardsListLeaderboardDefinitionsAsync"
description: "Lists the leaderboard definitions defined for the Title."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 08/20/2026
---

# PFLeaderboardsListLeaderboardDefinitionsAsync  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfleaderboards/functions/pfleaderboardslistleaderboarddefinitionsasync)

Lists the leaderboard definitions defined for the Title.  

## Syntax  
  
```cpp
HRESULT PFLeaderboardsListLeaderboardDefinitionsAsync(  
    PFEntityHandle entityHandle,  
    const PFLeaderboardsListLeaderboardDefinitionsRequest* request,  
    XAsyncBlock* async  
)  
```  
  
### Parameters  
  
**`entityHandle`** &nbsp; PFEntityHandle  
  
PFEntityHandle to use for authentication.  
  
**`request`** &nbsp; [PFLeaderboardsListLeaderboardDefinitionsRequest*](../../pfleaderboardstypes/structs/pfleaderboardslistleaderboarddefinitionsrequest.md)  
  
Populated request object.  
  
**`async`** &nbsp; XAsyncBlock*  
*_Inout_*  
  
XAsyncBlock for the async operation.  
  
  
### Return value
Type: HRESULT
  
Result code for this API operation.
  
## Remarks  
  
This API is available on Windows, Linux, and macOS. See also LeaderboardDeleteLeaderboardDefinitionAsync. When the asynchronous task is complete, call [PFLeaderboardsListLeaderboardDefinitionsGetResultSize](pfleaderboardslistleaderboarddefinitionsgetresultsize.md) and [PFLeaderboardsListLeaderboardDefinitionsGetResult](pfleaderboardslistleaderboarddefinitionsgetresult.md) to get the result.
  
## Requirements  
  
**Header:** PFLeaderboards.h
  
## See also  
[PFLeaderboards members](../pfleaderboards_members.md)  

  
  
