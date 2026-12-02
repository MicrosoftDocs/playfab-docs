---
author: jasonsandlin
title: "PFUserGooglePlayGamesInfo"
description: "PFUserGooglePlayGamesInfo data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: "11/13/2026"
---

# PFUserGooglePlayGamesInfo  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pftypes/structs/pfusergoogleplaygamesinfo)

PFUserGooglePlayGamesInfo data model.  

## Syntax  
  
```cpp
typedef struct PFUserGooglePlayGamesInfo {  
    const char* googlePlayGamesPlayerAvatarImageUrl;  
    const char* googlePlayGamesPlayerDisplayName;  
    const char* googlePlayGamesPlayerId;  
} PFUserGooglePlayGamesInfo;  
```
  
### Members  
  
**`googlePlayGamesPlayerAvatarImageUrl`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Avatar image URL of the Google Play Games player.
  
**`googlePlayGamesPlayerDisplayName`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Display name of the Google Play Games player.
  
**`googlePlayGamesPlayerId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Google Play Games player ID.
  
  
## Requirements  
  
**Header:** PFTypes.h
  
## See also  
[PFTypes members](../pftypes_members.md)  

  
  
