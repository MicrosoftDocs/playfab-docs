---
author: ScottMunroMS
title: "PFLobbyDisconnectingReason"
description: "Reasons the client no longer has access to the Lobby."
ms.author: scmunro
ms.topic: reference
ms.service: azure-playfab
ms.date: 06/10/2025
---

# PFLobbyDisconnectingReason  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/playfabmultiplayerreference-cpp/pflobby/enums/pflobbydisconnectingreason)

Reasons the client no longer has access to the Lobby.    

## Syntax  
  
```cpp
enum class PFLobbyDisconnectingReason  : uint32_t  
{  
    NoLocalMembers = 0,  
    LobbyDeleted = 1,  
    ConnectionInterruption = 2,  
    LobbyServerLeft = 3,  
}  
```  
  
## Constants  
  
| Constant | Description |
| --- | --- |
| NoLocalMembers | The client is no longer connected to the lobby because none of the client's local entities are members. |  
| LobbyDeleted | The client is being disconnected from the lobby because the lobby's server owner deleted the lobby or the lobby expired due to inactivity. |  
| ConnectionInterruption | The client is being disconnected from the lobby because the client lost connection. |  
| LobbyServerLeft | The lobby's server owner is being disconnected from the lobby because it left the lobby. |  
  
  
## Requirements  
  
**Header:** PFLobby.h
  
## See also  
[PFLobby members](../pflobby_members.md)  

  
  
