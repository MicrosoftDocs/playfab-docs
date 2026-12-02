---
author: ScottMunroMS
title: "PFMatchmakingStateChangeType"
description: "The types of state changes that can occur in the Matchmaking library."
ms.author: scmunro
ms.topic: reference
ms.service: azure-playfab
ms.date: 04/11/2023
---

# PFMatchmakingStateChangeType  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/playfabmultiplayerreference-cpp/pfmatchmaking/enums/pfmatchmakingstatechangetype)

The types of state changes that can occur in the Matchmaking library.    

## Syntax  
  
```cpp
enum class PFMatchmakingStateChangeType  : uint32_t  
{  
    TicketStatusChanged = 0,  
    TicketCompleted = 1,  
}  
```  
  
## Constants  
  
| Constant | Description |
| --- | --- |
| TicketStatusChanged | A matchmaking ticket status has changed.<br/><br/> The PFMatchmakingStateChange object should be cast to a [PFMatchmakingTicketStatusChangedStateChange](../structs/pfmatchmakingticketstatuschangedstatechange.md) object for more information. |  
| TicketCompleted | A matchmaking ticket has completed.<br/><br/> The PFMatchmakingStateChange object should be cast to a [PFMatchmakingTicketCompletedStateChange](../structs/pfmatchmakingticketcompletedstatechange.md) object for more information. |  
  
  
## Requirements  
  
**Header:** PFMatchmaking.h
  
## See also  
[PFMatchmaking members](../pfmatchmaking_members.md)  

  
  
