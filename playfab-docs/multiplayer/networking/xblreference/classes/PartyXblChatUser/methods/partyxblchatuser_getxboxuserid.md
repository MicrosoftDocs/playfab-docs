---
author: ScottMunroMS
title: "PartyXblChatUser::GetXboxUserId"
description: "PartyXblChatUser::GetXboxUserId in PartyXboxLive.h returns the XBOX user ID (XUID) tied to a chat user in the PlayFab Party XBOX Live helper library."
ms.author: scmunro
ms.topic: reference
ms.service: azure-playfab
ms.date: "11/13/2026"
---

# PartyXblChatUser::GetXboxUserId  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/networking/xblreference/classes/PartyXblChatUser/methods/partyxblchatuser_getxboxuserid)

Gets the XBOX user ID associated with this user.  

## Syntax  
  
```cpp
PartyError GetXboxUserId(  
    uint64_t* xboxUserId  
)  
```  
  
### Parameters  
  
**`xboxUserId`** &nbsp; uint64_t*  
*output*  
  
The output XBOX user ID.  
  
  
### Return value  
PartyError
  
```c_partyErrorSuccess``` if the call succeeded or an error code otherwise. The human-readable form of the error code can be retrieved via [PartyXblManager::GetErrorMessage()](../../PartyXblManager/methods/partyxblmanager_geterrormessage.md).
  
  
## Requirements  
  
**Header:** PartyXboxLive.h

**Library:** PartyXboxLive.lib

**Supported platforms:** Windows PC, XBOX One family consoles, and XBOX Series X|S consoles, in the XBOX Game Development Kit (GDK). For the Party SDKs for other platforms, see [PlayFab Party SDKs](../../../../party-sdks.md).
  
## See also  
[PartyXblChatUser](../partyxblchatuser.md)  

  
  
