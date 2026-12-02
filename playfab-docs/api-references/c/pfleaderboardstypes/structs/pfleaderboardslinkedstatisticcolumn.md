---
author: jasonsandlin
title: "PFLeaderboardsLinkedStatisticColumn"
description: "PFLeaderboardsLinkedStatisticColumn data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 08/20/2026
---

# PFLeaderboardsLinkedStatisticColumn  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfleaderboardstypes/structs/pfleaderboardslinkedstatisticcolumn)

PFLeaderboardsLinkedStatisticColumn data model.  

## Syntax  
  
```cpp
typedef struct PFLeaderboardsLinkedStatisticColumn {  
    const char* linkedStatisticColumnName;  
    const char* linkedStatisticName;  
} PFLeaderboardsLinkedStatisticColumn;  
```
  
### Members  
  
**`linkedStatisticColumnName`** &nbsp; const char*  
*is null-terminated*  
  
The name of the statistic column that this leaderboard column is sourced from.
  
**`linkedStatisticName`** &nbsp; const char*  
*is null-terminated*  
  
The name of the statistic.
  
  
## Requirements  
  
**Header:** PFLeaderboardsTypes.h
  
## See also  
[PFLeaderboardsTypes members](../pfleaderboardstypes_members.md)  

  
  
