---
author: jasonsandlin
title: "PFLeaderboardsLeaderboardVersionEndConfig"
description: "PFLeaderboardsLeaderboardVersionEndConfig data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 08/20/2026
---

# PFLeaderboardsLeaderboardVersionEndConfig  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfleaderboardstypes/structs/pfleaderboardsleaderboardversionendconfig)

PFLeaderboardsLeaderboardVersionEndConfig data model.  

## Syntax  
  
```cpp
typedef struct PFLeaderboardsLeaderboardVersionEndConfig {  
    PFEventType eventType;  
} PFLeaderboardsLeaderboardVersionEndConfig;  
```
  
### Members  
  
**`eventType`** &nbsp; [PFEventType](../../pftypes/enums/pfeventtype.md)  
  
The type of event to emit when the leaderboard version end.
  
  
## Requirements  
  
**Header:** PFLeaderboardsTypes.h
  
## See also  
[PFLeaderboardsTypes members](../pfleaderboardstypes_members.md)  

  
  
