---
author: ScottMunroMS
title: "PFMatchmakingTicketStatusChangedStateChange"
description: "Information specific to the *TicketStatusChanged* type of state change."
ms.author: scmunro
ms.topic: reference
ms.service: azure-playfab
ms.date: 03/15/2022
---

# PFMatchmakingTicketStatusChangedStateChange  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/playfabmultiplayerreference-cpp/pfmatchmaking/structs/pfmatchmakingticketstatuschangedstatechange)

Information specific to the *TicketStatusChanged* type of state change.  

## Syntax  
  
```cpp
struct PFMatchmakingTicketStatusChangedStateChange : PFMatchmakingStateChange {  
    PFMatchmakingTicketHandle ticket;  
}  
```
  
### Members  
  
**`ticket`** &nbsp; PFMatchmakingTicketHandle  
*must not be null*  
  
The matchmaking ticket whose status changed.
  
The new ticket status can be retrieved via [PFMatchmakingTicketGetStatus](../functions/pfmatchmakingticketgetstatus.md).
  
  
## Requirements  
  
**Header:** PFMatchmaking.h
  
## See also  
[PFMatchmaking members](../pfmatchmaking_members.md)  

  
  
