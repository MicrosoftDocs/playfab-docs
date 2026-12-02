---
author: jasonsandlin
title: "PFLeaderboardsListLeaderboardDefinitionsResponse"
description: "PFLeaderboardsListLeaderboardDefinitionsResponse data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 08/20/2026
---

# PFLeaderboardsListLeaderboardDefinitionsResponse  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfleaderboardstypes/structs/pfleaderboardslistleaderboarddefinitionsresponse)

PFLeaderboardsListLeaderboardDefinitionsResponse data model.  

## Syntax  
  
```cpp
typedef struct PFLeaderboardsListLeaderboardDefinitionsResponse {  
    PFLeaderboardsLeaderboardDefinition const* leaderboardDefinitions;  
    uint32_t leaderboardDefinitionsCount;  
    int32_t pageSize;  
    const char* skipToken;  
} PFLeaderboardsListLeaderboardDefinitionsResponse;  
```
  
### Members  
  
**`leaderboardDefinitions`** &nbsp; [PFLeaderboardsLeaderboardDefinition](pfleaderboardsleaderboarddefinition.md) const*  
*may be nullptr*  
  
(Optional) List of leaderboard definitions for the title.
  
**`leaderboardDefinitionsCount`** &nbsp; uint32_t  
  
Count of leaderboardDefinitions
  
**`pageSize`** &nbsp; int32_t  
  
The page size on the response.
  
**`skipToken`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The skip token for the paged response.
  
  
## Requirements  
  
**Header:** PFLeaderboardsTypes.h
  
## See also  
[PFLeaderboardsTypes members](../pfleaderboardstypes_members.md)  

  
  
