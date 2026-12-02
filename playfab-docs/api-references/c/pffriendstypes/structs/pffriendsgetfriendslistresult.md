---
author: jasonsandlin
title: "PFFriendsGetFriendsListResult"
description: "Reference for the PFFriendsGetFriendsListResult struct in PFFriendsTypes.h, which returns an optional array of PlayFab friends and the friend count."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: "11/13/2026"
---

# PFFriendsGetFriendsListResult  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pffriendstypes/structs/pffriendsgetfriendslistresult)

PFFriendsGetFriendsListResult data model. If any additional services are queried for the user's friends, those friends who also have a PlayFab account registered for the title will be returned in the results. For Facebook, user has to have logged into the title's Facebook app recently, and only friends who also plays this game will be included. Note: If the user authenticated with AuthenticationToken when calling LoginWithFacebook, instead of AccessToken, an empty list will be returned. For XBOX Live, user has to have logged into the XBOX Live recently, and only friends who also play this game will be included. XBOX Live friends include all users the caller is following, regardless of whether those users follow the caller back. This differs from FindFriendLobbies, which only considers mutual XBOX Live friends.  

## Syntax  
  
```cpp
typedef struct PFFriendsGetFriendsListResult {  
    PFFriendsFriendInfo const* friends;  
    uint32_t friendsCount;  
} PFFriendsGetFriendsListResult;  
```
  
### Members  
  
**`friends`** &nbsp; [PFFriendsFriendInfo](pffriendsfriendinfo.md) const*  
*may be nullptr*  
  
(Optional) Array of friends found.
  
**`friendsCount`** &nbsp; uint32_t  
  
Count of friends
  
  
## Requirements  
  
**Header:** PFFriendsTypes.h
  
## See also  
[PFFriendsTypes members](../pffriendstypes_members.md)  

  
  
