---
author: ScottMunroMS
title: "PartyXblLocalChatUser::GetRequiredChatPermissionInfo"
description: Gets the cached required chat permission information related to a target chat user.
ms.author: scmunro
ms.topic: reference
ms.service: azure-playfab
ms.date: "11/13/2026"
---

# PartyXblLocalChatUser::GetRequiredChatPermissionInfo  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/networking/xblreference/classes/PartyXblLocalChatUser/methods/partyxbllocalchatuser_getrequiredchatpermissioninfo)

Gets the cached required chat permission information related to a target chat user.  

## Syntax  
  
```cpp
PartyError GetRequiredChatPermissionInfo(  
    const PartyXblChatUser* targetChatUser,  
    PartyXblChatPermissionInfo* chatPermissionInfo  
)  
```  
  
### Parameters  
  
**`targetChatUser`** &nbsp; [PartyXblChatUser*](../../PartyXblChatUser/partyxblchatuser.md)  
  
The chat user for which permissions relative to the local chat user should be retrieved.  
  
**`chatPermissionInfo`** &nbsp; [PartyXblChatPermissionInfo*](../../../structs/partyxblchatpermissioninfo.md)  
*output*  
  
The output chat permission info object. The chat permission info object contains the most permissive chat permission possible while still respecting XBOX Live requirements.  
  
  
### Return value  
PartyError
  
```c_partyErrorSuccess``` if the call succeeded or an error code otherwise. The human-readable form of the error code can be retrieved via [PartyXblManager::GetErrorMessage()](../../PartyXblManager/methods/partyxblmanager_geterrormessage.md).
  
  
## Requirements  
  
**Header:** PartyXboxLive.h

**Library:** PartyXboxLive.lib

**Supported platforms:** Windows PC, XBOX One family consoles, and XBOX Series X|S consoles, in the XBOX Game Development Kit (GDK). For the Party SDKs for other platforms, see [PlayFab Party SDKs](../../../../party-sdks.md).
  
## See also  
[PartyXblLocalChatUser](../partyxbllocalchatuser.md)  
[PartyXblCreateLocalChatUserCompletedStateChange](../../../structs/partyxblcreatelocalchatusercompletedstatechange.md)  
[PartyXblRequiredChatPermissionInfoChangedStateChange](../../../structs/partyxblrequiredchatpermissioninfochangedstatechange.md)
  
  
