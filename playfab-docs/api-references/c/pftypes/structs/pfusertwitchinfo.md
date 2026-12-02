---
author: jasonsandlin
title: "PFUserTwitchInfo"
description: "PFUserTwitchInfo data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFUserTwitchInfo  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pftypes/structs/pfusertwitchinfo)

PFUserTwitchInfo data model.  

## Syntax  
  
```cpp
typedef struct PFUserTwitchInfo {  
    const char* twitchId;  
    const char* twitchUserName;  
} PFUserTwitchInfo;  
```
  
### Members  
  
**`twitchId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Twitch ID.
  
**`twitchUserName`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Twitch Username.
  
  
## Requirements  
  
**Header:** PFTypes.h
  
## See also  
[PFTypes members](../pftypes_members.md)  

  
  
