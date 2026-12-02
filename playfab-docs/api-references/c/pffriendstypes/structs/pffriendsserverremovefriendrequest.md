---
author: jasonsandlin
title: "PFFriendsServerRemoveFriendRequest"
description: "PFFriendsServerRemoveFriendRequest data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFFriendsServerRemoveFriendRequest  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pffriendstypes/structs/pffriendsserverremovefriendrequest)

PFFriendsServerRemoveFriendRequest data model.  

## Syntax  
  
```cpp
typedef struct PFFriendsServerRemoveFriendRequest {  
    const char* friendPlayFabId;  
    const char* playFabId;  
} PFFriendsServerRemoveFriendRequest;  
```
  
### Members  
  
**`friendPlayFabId`** &nbsp; const char*  
*is null-terminated*  
  
PlayFab identifier of the friend account which is to be removed.
  
**`playFabId`** &nbsp; const char*  
*is null-terminated*  
  
Unique PlayFab assigned ID of the user on whom the operation will be performed.
  
  
## Requirements  
  
**Header:** PFFriendsTypes.h
  
## See also  
[PFFriendsTypes members](../pffriendstypes_members.md)  

  
  
