---
author: ScottMunroMS
title: "PFMultiplayerJoinArrangedLobby"
description: "Joins a lobby using a service-provided arrangement string, initializing an empty lobby with the supplied configuration."
ms.author: scmunro
ms.topic: reference
ms.service: azure-playfab
ms.date: "11/13/2026"
---

# PFMultiplayerJoinArrangedLobby  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/playfabmultiplayerreference-cpp/pflobby/functions/pfmultiplayerjoinarrangedlobby)

Joins a lobby using an arrangement string provided by another service, such as matchmaking. If no one has joined the lobby yet, the lobby is initialized using the configuration parameters.  

## Syntax  
  
```cpp
HRESULT PFMultiplayerJoinArrangedLobby(  
    PFMultiplayerHandle handle,  
    const PFEntityKey* newMember,  
    const char* arrangementString,  
    const PFLobbyArrangedJoinConfiguration* configuration,  
    void* asyncContext,  
    PFLobbyHandle* lobby  
)  
```  
  
### Parameters  
  
**`handle`** &nbsp; PFMultiplayerHandle  
  
The handle of the PFMultiplayer API instance.  
  
**`newMember`** &nbsp; [const PFEntityKey*](../../pfmultiplayer/pfentitykey_clientsdk.md)  
  
The local PlayFab entity joining the lobby.  
  
**`arrangementString`** &nbsp; const char*  
*is null-terminated*  
  
The arrangement string used by the entity to join the lobby.  
  
**`configuration`** &nbsp; [const PFLobbyArrangedJoinConfiguration*](../structs/pflobbyarrangedjoinconfiguration.md)  
  
The initial configuration data used to initialize the lobby, if no one has joined the lobby yet.  
  
**`asyncContext`** &nbsp; void*  
*optional*  
  
An optional, app-defined, pointer-sized context value that can be used to associate the completion state change with this call.  
  
**`lobby`** &nbsp; PFLobbyHandle*  
*optional, library-allocated output*  
  
An optional output lobby handle. If the call succeeds, the handle is available immediately, before the asynchronous operation completes, and you can use it to queue other operations on the lobby.  
  
  
### Return value
Type: HRESULT
  
```S_OK``` if the call succeeded or an error code otherwise. The human-readable form of the error code can be retrieved via [PFMultiplayerGetErrorMessage()](../../pfmultiplayer/functions/pfmultiplayergeterrormessage.md).
  
## Remarks  
  
This is an asynchronous operation. Upon successful completion, the title will be provided a [PFLobbyMemberAddedStateChange](../structs/pflobbymemberaddedstatechange.md) followed by a [PFLobbyJoinArrangedLobbyCompletedStateChange](../structs/pflobbyjoinarrangedlobbycompletedstatechange.md) with the [PFLobbyJoinArrangedLobbyCompletedStateChange::result](../structs/pflobbyjoinarrangedlobbycompletedstatechange.md) field set to ```S_OK```. Upon a failed completion, the title will be provided a [PFLobbyJoinArrangedLobbyCompletedStateChange](../structs/pflobbyjoinarrangedlobbycompletedstatechange.md) with the [PFLobbyJoinArrangedLobbyCompletedStateChange::result](../structs/pflobbyjoinarrangedlobbycompletedstatechange.md) field set to a failure. <br /><br /> When using matchmaking through this library, the [PFMatchmakingMatchDetails::lobbyArrangementString](../../pfmatchmaking/structs/pfmatchmakingmatchdetails.md) can be used with this method to join a lobby with all of the users that have been matched together.
  
Before you call this function, call [PFMultiplayerSetEntityToken](../../pfmultiplayer/functions/pfmultiplayersetentitytoken.md) for `newMember`. If no token is set for that entity, the call fails synchronously.
  
## Requirements  
  
**Header:** PFLobby.h  
  
## See also  
[PFLobby members](../pflobby_members.md)  

  
  
