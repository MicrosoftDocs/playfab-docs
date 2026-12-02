---
author: ScottMunroMS
title: "PFMatchmakingStateChange"
description: "A generic, base structure representation of an event or change in state in the Matchmaking library."
ms.author: scmunro
ms.topic: reference
ms.service: azure-playfab
ms.date: 04/11/2023
---

# PFMatchmakingStateChange  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/playfabmultiplayerreference-cpp/pfmatchmaking/structs/pfmatchmakingstatechange)

A generic, base structure representation of an event or change in state in the Matchmaking library.  

## Syntax  
  
```cpp
struct PFMatchmakingStateChange {  
    PFMatchmakingStateChangeType stateChangeType;  
}  
```
  
### Members  
  
**`stateChangeType`** &nbsp; [PFMatchmakingStateChangeType](../enums/pfmatchmakingstatechangetype.md)  
  
The specific type of the state change represented.
  
Use this field to determine which corresponding derived structure is represented by this PFMatchmakingStateChange structure header.
  
## Remarks  
  
PFMatchmakingStateChange structures are reported by [PFMultiplayerStartProcessingMatchmakingStateChanges()](../functions/pfmultiplayerstartprocessingmatchmakingstatechanges.md) for the title to handle and then promptly pass back via the [PFMultiplayerFinishProcessingMatchmakingStateChanges()](../functions/pfmultiplayerfinishprocessingmatchmakingstatechanges.md) method. <br /><br /> The ```stateChangeType``` field indicates which kind of state change occurred, and this base structure should then be cast to a more specific derived structure to retrieve additional event-specific information.
  
## Requirements  
  
**Header:** PFMatchmaking.h
  
## See also  
[PFMatchmaking members](../pfmatchmaking_members.md)  
[PFMultiplayerStartProcessingMatchmakingStateChanges](../functions/pfmultiplayerstartprocessingmatchmakingstatechanges.md)  
[PFMultiplayerFinishProcessingMatchmakingStateChanges](../functions/pfmultiplayerfinishprocessingmatchmakingstatechanges.md)
  
  
