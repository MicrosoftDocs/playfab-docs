---
author: jasonsandlin
title: "PFPlatformSpecificAwardSteamAchievementItem"
description: "PFPlatformSpecificAwardSteamAchievementItem data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 08/20/2026
---

# PFPlatformSpecificAwardSteamAchievementItem  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfplatformspecifictypes/structs/pfplatformspecificawardsteamachievementitem)

PFPlatformSpecificAwardSteamAchievementItem data model.  

## Syntax  
  
```cpp
typedef struct PFPlatformSpecificAwardSteamAchievementItem {  
    const char* achievementName;  
    const char* playFabId;  
    bool result;  
} PFPlatformSpecificAwardSteamAchievementItem;  
```
  
### Members  
  
**`achievementName`** &nbsp; const char*  
*is null-terminated*  
  
Unique Steam achievement name.
  
**`playFabId`** &nbsp; const char*  
*is null-terminated*  
  
Unique PlayFab assigned ID of the user on whom the operation will be performed.
  
**`result`** &nbsp; bool  
  
Result of the award attempt (only valid on response, not on request).
  
  
## Requirements  
  
**Header:** PFPlatformSpecificTypes.h
  
## See also  
[PFPlatformSpecificTypes members](../pfplatformspecifictypes_members.md)  

  
  
