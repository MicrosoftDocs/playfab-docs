---
author: ScottMunroMS
title: "PFLobbyLeaveLobbyCompletedStateChange"
description: "Information specific to the *LeaveLobbyCompleted* type of state change."
ms.author: scmunro
ms.topic: reference
ms.service: azure-playfab
ms.date: 03/15/2022
---

# PFLobbyLeaveLobbyCompletedStateChange  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/playfabmultiplayerreference-cpp/pflobby/structs/pflobbyleavelobbycompletedstatechange)

Information specific to the *LeaveLobbyCompleted* type of state change.  

## Syntax  
  
```cpp
struct PFLobbyLeaveLobbyCompletedStateChange : PFLobbyStateChange {  
    PFLobbyHandle lobby;  
    const PFEntityKey* localUser;  
    void* asyncContext;  
}  
```
  
### Members  
  
**`lobby`** &nbsp; PFLobbyHandle  
*must not be null*  
  
The lobby provided to the call associated with this state change.
  
**`localUser`** &nbsp; const [PFEntityKey](../../pfmultiplayer/pfentitykey_clientsdk.md)*  
*may be nullptr*  
  
The local user provided to the call associated with this state change. May be null.
  
If this value is null it signifies that the title requested all local members leave the specified lobby.
  
**`asyncContext`** &nbsp; void*  
  
The async context provided to the call associated with this state change.
  
  
## Requirements  
  
**Header:** PFLobby.h
  
## See also  
[PFLobby members](../pflobby_members.md)  

  
  
