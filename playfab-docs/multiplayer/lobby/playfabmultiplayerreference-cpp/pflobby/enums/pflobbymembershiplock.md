---
author: ScottMunroMS
title: "PFLobbyMembershipLock"
description: "Values representing the state of the lobby's membership lock."
ms.author: scmunro
ms.topic: reference
ms.service: azure-playfab
ms.date: 01/03/2022
---

# PFLobbyMembershipLock  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/playfabmultiplayerreference-cpp/pflobby/enums/pflobbymembershiplock)

Values representing the state of the lobby's membership lock.    

## Syntax  
  
```cpp
enum class PFLobbyMembershipLock  : uint32_t  
{  
    Unlocked = 0,  
    Locked = 1,  
}  
```  
  
## Constants  
  
| Constant | Description |
| --- | --- |
| Unlocked | Lobby membership is unlocked. New members will not be prevented from joining. |  
| Locked | Lobby membership is locked. New members will be prevented from joining. |  
  
  
## Requirements  
  
**Header:** PFLobby.h
  
## See also  
[PFLobby members](../pflobby_members.md)  

  
  
