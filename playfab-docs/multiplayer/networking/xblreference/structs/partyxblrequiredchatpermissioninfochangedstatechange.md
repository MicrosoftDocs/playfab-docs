---
author: ScottMunroMS
title: "PartyXblRequiredChatPermissionInfoChangedStateChange"
description: "Information specific to the *RequiredChatPermissionInfoChanged* type of state change."
ms.author: scmunro
ms.topic: reference
ms.service: azure-playfab
ms.date: "11/13/2026"
---

# PartyXblRequiredChatPermissionInfoChangedStateChange  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/networking/xblreference/structs/partyxblrequiredchatpermissioninfochangedstatechange)

Information specific to the *RequiredChatPermissionInfoChanged* type of state change.  

## Syntax  
  
```cpp
struct PartyXblRequiredChatPermissionInfoChangedStateChange : PartyXblStateChange {  
    PartyXblLocalChatUser* localChatUser;  
    PartyXblChatUser* targetChatUser;  
}  
```
  
### Members  
  
**`localChatUser`** &nbsp; [PartyXblLocalChatUser](../classes/PartyXblLocalChatUser/partyxbllocalchatuser.md)*  
  
The local chat user for which the chat permission info applies to.
  
**`targetChatUser`** &nbsp; [PartyXblChatUser](../classes/PartyXblChatUser/partyxblchatuser.md)*  
  
The chat user the chat permission info should be applied to.
  
## Remarks  
  
Use [PartyXblLocalChatUser::GetRequiredChatPermissionInfo()](../classes/PartyXblLocalChatUser/methods/partyxbllocalchatuser_getrequiredchatpermissioninfo.md) with the ```targetChatUser``` provided in this state change to get the new chat permission information.
  
## Requirements  
  
**Header:** PartyXboxLive.h

**Library:** PartyXboxLive.lib

**Supported platforms:** Windows PC, XBOX One family consoles, and XBOX Series X|S consoles, in the XBOX Game Development Kit (GDK). For the Party SDKs for other platforms, see [PlayFab Party SDKs](../../party-sdks.md).
  
## See also  
[PartyXboxLive members](../partyxboxlive_members.md)  

  
  
