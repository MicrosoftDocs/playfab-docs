---
author: jasonsandlin
title: "PFLeaderboardsLeaderboardColumn"
description: "PFLeaderboardsLeaderboardColumn data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 08/20/2026
---

# PFLeaderboardsLeaderboardColumn  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfleaderboardstypes/structs/pfleaderboardsleaderboardcolumn)

PFLeaderboardsLeaderboardColumn data model.  

## Syntax  
  
```cpp
typedef struct PFLeaderboardsLeaderboardColumn {  
    PFLeaderboardsLinkedStatisticColumn const* linkedStatisticColumn;  
    const char* name;  
    PFLeaderboardsLeaderboardSortDirection sortDirection;  
} PFLeaderboardsLeaderboardColumn;  
```
  
### Members  
  
**`linkedStatisticColumn`** &nbsp; [PFLeaderboardsLinkedStatisticColumn](pfleaderboardslinkedstatisticcolumn.md) const*  
*may be nullptr*  
  
(Optional) If the value for this column is sourced from a statistic, details of the linked column. Null if the leaderboard is not linked.
  
**`name`** &nbsp; const char*  
*is null-terminated*  
  
A name for the leaderboard column, unique per leaderboard definition.
  
**`sortDirection`** &nbsp; [PFLeaderboardsLeaderboardSortDirection](../enums/pfleaderboardsleaderboardsortdirection.md)  
  
The sort direction for this column.
  
  
## Requirements  
  
**Header:** PFLeaderboardsTypes.h
  
## See also  
[PFLeaderboardsTypes members](../pfleaderboardstypes_members.md)  

  
  
