---
author: jasonsandlin
title: "PFFriendsServerGetFriendsListRequest"
description: "PFFriendsServerGetFriendsListRequest data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFFriendsServerGetFriendsListRequest  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pffriendstypes/structs/pffriendsservergetfriendslistrequest)

PFFriendsServerGetFriendsListRequest data model.  

## Syntax  
  
```cpp
typedef struct PFFriendsServerGetFriendsListRequest {  
    PFStringDictionaryEntry const* customTags;  
    uint32_t customTagsCount;  
    PFFriendsExternalFriendSources const* externalPlatformFriends;  
    bool const* namespaceWide;  
    const char* playFabId;  
    PFPlayerProfileViewConstraints const* profileConstraints;  
    const char* xboxToken;  
} PFFriendsServerGetFriendsListRequest;  
```
  
### Members  
  
**`customTags`** &nbsp; [PFStringDictionaryEntry](../../pftypes/structs/pfstringdictionaryentry.md) const*  
*may be nullptr*  
  
(Optional) The optional custom tags associated with the request (e.g. build number, external trace identifiers, etc.).
  
**`customTagsCount`** &nbsp; uint32_t  
  
Count of customTags
  
**`externalPlatformFriends`** &nbsp; [PFFriendsExternalFriendSources](../enums/pffriendsexternalfriendsources.md) const*  
*may be nullptr*  
  
(Optional) Indicates which other platforms' friends should be included in the response. In HTTP, it is represented as a comma-separated list of platforms.
  
**`namespaceWide`** &nbsp; bool const*  
*may be nullptr*  
  
(Optional) If true, include friends from the same namespace even if they have not logged in to the current title. Defaults to false.
  
**`playFabId`** &nbsp; const char*  
*is null-terminated*  
  
PlayFab identifier of the player whose friend list to get.
  
**`profileConstraints`** &nbsp; [PFPlayerProfileViewConstraints](../../pftypes/structs/pfplayerprofileviewconstraints.md) const*  
*may be nullptr*  
  
(Optional) If non-null, this determines which properties of the resulting player profiles to return. For API calls from the client, only the allowed client profile properties for the title may be requested. These allowed properties are configured in the Game Manager "Client Profile Options" tab in the "Settings" section.
  
**`xboxToken`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) XBOX token if XBOX friends should be included. Requires XBOX be configured on PlayFab. When provided, all XBOX Live users the caller is following are included regardless of whether they follow the caller back.
  
  
## Requirements  
  
**Header:** PFFriendsTypes.h
  
## See also  
[PFFriendsTypes members](../pffriendstypes_members.md)  

  
  
