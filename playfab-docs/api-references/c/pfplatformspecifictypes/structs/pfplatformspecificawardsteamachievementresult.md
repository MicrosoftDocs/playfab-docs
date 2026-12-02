---
author: jasonsandlin
title: "PFPlatformSpecificAwardSteamAchievementResult"
description: "PFPlatformSpecificAwardSteamAchievementResult data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 08/20/2026
---

# PFPlatformSpecificAwardSteamAchievementResult  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfplatformspecifictypes/structs/pfplatformspecificawardsteamachievementresult)

PFPlatformSpecificAwardSteamAchievementResult data model.  

## Syntax  
  
```cpp
typedef struct PFPlatformSpecificAwardSteamAchievementResult {  
    PFPlatformSpecificAwardSteamAchievementItem const* achievementResults;  
    uint32_t achievementResultsCount;  
} PFPlatformSpecificAwardSteamAchievementResult;  
```
  
### Members  
  
**`achievementResults`** &nbsp; [PFPlatformSpecificAwardSteamAchievementItem](pfplatformspecificawardsteamachievementitem.md) const*  
*may be nullptr*  
  
(Optional) Array of achievements granted.
  
**`achievementResultsCount`** &nbsp; uint32_t  
  
Count of achievementResults
  
  
## Requirements  
  
**Header:** PFPlatformSpecificTypes.h
  
## See also  
[PFPlatformSpecificTypes members](../pfplatformspecifictypes_members.md)  

  
  
