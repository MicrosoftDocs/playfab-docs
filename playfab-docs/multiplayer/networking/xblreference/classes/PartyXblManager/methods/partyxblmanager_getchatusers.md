---
author: ScottMunroMS
title: "PartyXblManager::GetChatUsers"
description: Gets an array containing all chat users created by CreateLocalChatUser() and CreateRemoteChatUser().
ms.author: scmunro
ms.topic: reference
ms.service: azure-playfab
ms.date: "11/13/2026"
---

# PartyXblManager::GetChatUsers  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/networking/xblreference/classes/PartyXblManager/methods/partyxblmanager_getchatusers)

Gets an array containing all chat users created by [CreateLocalChatUser()](partyxblmanager_createlocalchatuser.md) and [CreateRemoteChatUser()](partyxblmanager_createremotechatuser.md).  

## Syntax  
  
```cpp
PartyError GetChatUsers(  
    uint32_t* userCount,  
    PartyXblChatUserArray* chatUsers  
) const  
```  
  
### Parameters  
  
**`userCount`** &nbsp; uint32_t*  
*output*  
  
An output value indicating the number of chat users provided in `chatUsers`.  
  
**`chatUsers`** &nbsp; [PartyXblChatUserArray*](../../../xbltypedefs.md)  
*library-allocated output array of size `*userCount`*  
  
A library-allocated output array containing the local and remote chat users.  
  
  
### Return value  
PartyError
  
```c_partyErrorSuccess``` if the call succeeded or an error code otherwise. The human-readable form of the error code can be retrieved via [GetErrorMessage()](partyxblmanager_geterrormessage.md).
  
## Remarks  
  
The array is backed by the library's internal memory. The array is only valid until the next call to either [CreateLocalChatUser()](partyxblmanager_createlocalchatuser.md), [CreateRemoteChatUser()](partyxblmanager_createremotechatuser.md), [StartProcessingStateChanges()](partyxblmanager_startprocessingstatechanges.md) or [DestroyChatUser()](partyxblmanager_destroychatuser.md). A call to DestroyChatUser() will also immediately invalidate the chat user object.
  
## Requirements  
  
**Header:** PartyXboxLive.h

**Library:** PartyXboxLive.lib

**Supported platforms:** Windows PC, XBOX One family consoles, and XBOX Series X|S consoles, in the XBOX Game Development Kit (GDK). For the Party SDKs for other platforms, see [PlayFab Party SDKs](../../../../party-sdks.md).
  
## See also  
[PartyXblManager](../partyxblmanager.md)  
[PartyXblManager::CreateLocalChatUser](partyxblmanager_createlocalchatuser.md)  
[PartyXblManager::CreateRemoteChatUser](partyxblmanager_createremotechatuser.md)  
[PartyXblManager::DestroyChatUser](partyxblmanager_destroychatuser.md)
  
  
