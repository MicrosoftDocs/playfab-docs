---
author: jasonsandlin
title: "PFLeaderboardsLeaderboardEventEmissionConfig"
description: "PFLeaderboardsLeaderboardEventEmissionConfig data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 08/20/2026
---

# PFLeaderboardsLeaderboardEventEmissionConfig  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfleaderboardstypes/structs/pfleaderboardsleaderboardeventemissionconfig)

PFLeaderboardsLeaderboardEventEmissionConfig data model.  

## Syntax  
  
```cpp
typedef struct PFLeaderboardsLeaderboardEventEmissionConfig {  
    PFLeaderboardsLeaderboardEntityRankOnVersionEndConfig const* entityRankOnVersionEndConfig;  
    PFLeaderboardsLeaderboardVersionEndConfig const* versionEndConfig;  
} PFLeaderboardsLeaderboardEventEmissionConfig;  
```
  
### Members  
  
**`entityRankOnVersionEndConfig`** &nbsp; [PFLeaderboardsLeaderboardEntityRankOnVersionEndConfig](pfleaderboardsleaderboardentityrankonversionendconfig.md) const*  
*may be nullptr*  
  
(Optional) This event emits the top ranks of the leaderboard when the leaderboard version end.
  
**`versionEndConfig`** &nbsp; [PFLeaderboardsLeaderboardVersionEndConfig](pfleaderboardsleaderboardversionendconfig.md) const*  
*may be nullptr*  
  
(Optional) This event is emitted when the leaderboard version end.
  
  
## Requirements  
  
**Header:** PFLeaderboardsTypes.h
  
## See also  
[PFLeaderboardsTypes members](../pfleaderboardstypes_members.md)  

  
  
