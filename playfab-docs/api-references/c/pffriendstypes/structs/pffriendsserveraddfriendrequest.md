---
author: jasonsandlin
title: "PFFriendsServerAddFriendRequest"
description: "PFFriendsServerAddFriendRequest data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFFriendsServerAddFriendRequest  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pffriendstypes/structs/pffriendsserveraddfriendrequest)

PFFriendsServerAddFriendRequest data model.  

## Syntax  
  
```cpp
typedef struct PFFriendsServerAddFriendRequest {  
    const char* friendEmail;  
    const char* friendPlayFabId;  
    const char* friendTitleDisplayName;  
    const char* friendUsername;  
    const char* playFabId;  
} PFFriendsServerAddFriendRequest;  
```
  
### Members  
  
**`friendEmail`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Email address of the user being added.
  
**`friendPlayFabId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The PlayFab identifier of the user being added.
  
**`friendTitleDisplayName`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Title-specific display name of the user to being added.
  
**`friendUsername`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The PlayFab username of the user being added.
  
**`playFabId`** &nbsp; const char*  
*is null-terminated*  
  
PlayFab identifier of the player to add a new friend.
  
  
## Requirements  
  
**Header:** PFFriendsTypes.h
  
## See also  
[PFFriendsTypes members](../pffriendstypes_members.md)  

  
  
