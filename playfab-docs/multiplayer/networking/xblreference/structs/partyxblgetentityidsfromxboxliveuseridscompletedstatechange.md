---
author: ScottMunroMS
title: "PartyXblGetEntityIdsFromXboxLiveUserIdsCompletedStateChange"
description: "Reference for the PartyXblGetEntityIdsFromXboxLiveUserIdsCompleted state change returning PlayFab Entity IDs mapped from XBOX user IDs."
ms.author: scmunro
ms.topic: reference
ms.service: azure-playfab
ms.date: "11/13/2026"
---

# PartyXblGetEntityIdsFromXboxLiveUserIdsCompletedStateChange  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/networking/xblreference/structs/partyxblgetentityidsfromxboxliveuseridscompletedstatechange)

Information specific to the *GetEntityIdsFromXboxLiveUserIdsCompleted* type of state change.  

## Syntax  
  
```cpp
struct PartyXblGetEntityIdsFromXboxLiveUserIdsCompletedStateChange : PartyXblStateChange {  
    PartyXblStateChangeResult result;  
    PartyError errorDetail;  
    PartyString xboxLiveSandbox;  
    PartyXblLocalChatUser* localChatUser;  
    void* asyncIdentifier;  
    uint32_t entityIdMappingCount;  
    const PartyXblXboxUserIdToPlayFabEntityIdMapping* entityIdMappings;  
}  
```
  
### Members  
  
**`result`** &nbsp; [PartyXblStateChangeResult](../enums/partyxblstatechangeresult.md)  
  
Indicates that the operation succeeded or the reason that it failed.
  
**`errorDetail`** &nbsp; [PartyError](../../reference/typedefs.md)  
  
A diagnostic value providing additional troubleshooting information regarding any potential error condition.
  
**`xboxLiveSandbox`** &nbsp; [PartyString](../../reference/typedefs.md)  
  
The device's XBOX Live sandbox which was used for this operation.
  
**`localChatUser`** &nbsp; [PartyXblLocalChatUser](../classes/PartyXblLocalChatUser/partyxbllocalchatuser.md)*  
  
The local chat user that was used to communicate with PlayFab.
  
**`asyncIdentifier`** &nbsp; void*  
  
The async identifier provided to the call associated with this state change.
  
**`entityIdMappingCount`** &nbsp; uint32_t  
  
The number of XBOX user ID to PlayFab Entity Id mappings.
  
**`entityIdMappings`** &nbsp; const [PartyXblXboxUserIdToPlayFabEntityIdMapping](partyxblxboxuseridtoplayfabentityidmapping.md)*  
*array of size `entityIdMappingCount`*  
  
A list of XBOX user ID to PlayFab Entity Id mappings.
  
  
## Requirements  
  
**Header:** PartyXboxLive.h

**Library:** PartyXboxLive.lib

**Supported platforms:** Windows PC, XBOX One family consoles, and XBOX Series X|S consoles, in the XBOX Game Development Kit (GDK). For the Party SDKs for other platforms, see [PlayFab Party SDKs](../../party-sdks.md).
  
## See also  
[PartyXboxLive members](../partyxboxlive_members.md)  

  
  
