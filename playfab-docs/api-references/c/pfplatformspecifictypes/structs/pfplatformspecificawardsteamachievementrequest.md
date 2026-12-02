---
author: jasonsandlin
title: "PFPlatformSpecificAwardSteamAchievementRequest"
description: "PFPlatformSpecificAwardSteamAchievementRequest data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 08/20/2026
---

# PFPlatformSpecificAwardSteamAchievementRequest  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfplatformspecifictypes/structs/pfplatformspecificawardsteamachievementrequest)

PFPlatformSpecificAwardSteamAchievementRequest data model.  

## Syntax  
  
```cpp
typedef struct PFPlatformSpecificAwardSteamAchievementRequest {  
    PFPlatformSpecificAwardSteamAchievementItem const* achievements;  
    uint32_t achievementsCount;  
} PFPlatformSpecificAwardSteamAchievementRequest;  
```
  
### Members  
  
**`achievements`** &nbsp; [PFPlatformSpecificAwardSteamAchievementItem](pfplatformspecificawardsteamachievementitem.md) const*  
  
Array of achievements to grant and the users to whom they are to be granted.
  
**`achievementsCount`** &nbsp; uint32_t  
  
Count of achievements
  
  
## Requirements  
  
**Header:** PFPlatformSpecificTypes.h
  
## See also  
[PFPlatformSpecificTypes members](../pfplatformspecifictypes_members.md)  

  
  
