---
author: ScottMunroMS
title: "PFMultiplayerCreateAndJoinLobby"
description: "Create a new lobby and add the creating PlayFab entity to it."
ms.author: scmunro
ms.topic: reference
ms.service: azure-playfab
ms.date: "11/13/2026"
---

# PFMultiplayerCreateAndJoinLobby  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/playfabmultiplayerreference-cpp/pflobby/functions/pfmultiplayercreateandjoinlobby)

Create a new lobby and add the creating PlayFab entity to it.  

## Syntax  
  
```cpp
HRESULT PFMultiplayerCreateAndJoinLobby(  
    PFMultiplayerHandle handle,  
    const PFEntityKey* creator,  
    const PFLobbyCreateConfiguration* createConfiguration,  
    const PFLobbyJoinConfiguration* joinConfiguration,  
    void* asyncContext,  
    PFLobbyHandle* lobby  
)  
```  
  
### Parameters  
  
**`handle`** &nbsp; PFMultiplayerHandle  
  
The handle of the PFMultiplayer API instance.  
  
**`creator`** &nbsp; [const PFEntityKey*](../../pfmultiplayer/pfentitykey_clientsdk.md)  
  
The local PlayFab entity creating the lobby.  
  
**`createConfiguration`** &nbsp; [const PFLobbyCreateConfiguration*](../structs/pflobbycreateconfiguration.md)  
  
The initial configuration data used when creating the lobby.  
  
**`joinConfiguration`** &nbsp; [const PFLobbyJoinConfiguration*](../structs/pflobbyjoinconfiguration.md)  
  
The initial configuration data for the member creating and joining the lobby.  
  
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
  
This is an asynchronous operation. Upon successful completion, the title will be provided a [PFLobbyMemberAddedStateChange](../structs/pflobbymemberaddedstatechange.md) followed by a [PFLobbyCreateAndJoinLobbyCompletedStateChange](../structs/pflobbycreateandjoinlobbycompletedstatechange.md) with the [PFLobbyCreateAndJoinLobbyCompletedStateChange::result](../structs/pflobbycreateandjoinlobbycompletedstatechange.md) field set to ```S_OK```. Upon a failed completion, the title will be provided a [PFLobbyCreateAndJoinLobbyCompletedStateChange](../structs/pflobbycreateandjoinlobbycompletedstatechange.md) with the [PFLobbyCreateAndJoinLobbyCompletedStateChange::result](../structs/pflobbycreateandjoinlobbycompletedstatechange.md) field set to a failure.
  
Before you call this function, call [PFMultiplayerSetEntityToken](../../pfmultiplayer/functions/pfmultiplayersetentitytoken.md) for `creator`. If no token is set for that entity, the call fails synchronously with `0x89236402` and no state change is provided. The call also fails synchronously with `0x89236404` if the `id` or `type` field of `creator` is null or empty, and with `E_POINTER` if `creator`, `createConfiguration` or `joinConfiguration` is null. If this call fails synchronously and you supplied the optional `lobby` output, `*lobby` is null. For all error codes, see [PlayFab Multiplayer C++ SDK error codes](../../pfmultiplayererrors.md).
  
## Requirements  
  
**Header:** PFLobby.h  
  
## See also  
[PFLobby members](../pflobby_members.md)  

  
  
