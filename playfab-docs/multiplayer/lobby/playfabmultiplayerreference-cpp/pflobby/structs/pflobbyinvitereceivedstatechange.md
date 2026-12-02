---
author: ScottMunroMS
title: "PFLobbyInviteReceivedStateChange"
description: "Information specific to the *InviteReceived* type of state change."
ms.author: scmunro
ms.topic: reference
ms.service: azure-playfab
ms.date: 06/10/2025
---

# PFLobbyInviteReceivedStateChange  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/playfabmultiplayerreference-cpp/pflobby/structs/pflobbyinvitereceivedstatechange)

Information specific to the *InviteReceived* type of state change.  

## Syntax  
  
```cpp
struct PFLobbyInviteReceivedStateChange : PFLobbyStateChange {  
    PFEntityKey listeningEntity;  
    PFEntityKey invitingEntity;  
    const char* connectionString;  
    const char* lobbyId;  
}  
```
  
### Members  
  
**`listeningEntity`** &nbsp; [PFEntityKey](../../pfmultiplayer/pfentitykey_clientsdk.md)  
  
The entity which is listening for invites and which has been invited.
  
**`invitingEntity`** &nbsp; [PFEntityKey](../../pfmultiplayer/pfentitykey_clientsdk.md)  
  
The entity which has invited the ```listeningEntity``` to a lobby.
  
**`connectionString`** &nbsp; const char*  
*is null-terminated*  
  
The connection string of the lobby to which the ```listeningEntity``` has been invited.
  
**`lobbyId`** &nbsp; const char*  
*is null-terminated*  
  
The ID of the lobby to which the ```listeningEntity``` has been invited.
  
  
## Requirements  
  
**Header:** PFLobby.h
  
## See also  
[PFLobby members](../pflobby_members.md)  

  
  
