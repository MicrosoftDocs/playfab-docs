---
author: ScottMunroMS
title: "PFLobbyDisconnectingStateChange"
description: "Information specific to the *Disconnecting* type of state change."
ms.author: scmunro
ms.topic: reference
ms.service: azure-playfab
ms.date: 03/15/2022
---

# PFLobbyDisconnectingStateChange  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/playfabmultiplayerreference-cpp/pflobby/structs/pflobbydisconnectingstatechange)

Information specific to the *Disconnecting* type of state change.  

## Syntax  
  
```cpp
struct PFLobbyDisconnectingStateChange : PFLobbyStateChange {  
    PFLobbyHandle lobby;  
    PFLobbyDisconnectingReason reason;  
}  
```
  
### Members  
  
**`lobby`** &nbsp; PFLobbyHandle  
*must not be null*  
  
The lobby that has started disconnecting.
  
**`reason`** &nbsp; [PFLobbyDisconnectingReason](../enums/pflobbydisconnectingreason.md)  
  
The reason the lobby started disconnecting.
  
## Remarks  
  
This state change signals that the lobby is in the process of disconnecting because there are no local members actively connected or attempting to reconnect to the lobby. At the point when this state change is provided by [PFMultiplayerStartProcessingLobbyStateChanges()](../functions/pfmultiplayerstartprocessinglobbystatechanges.md), some operations which require a connected lobby object will begin to fail such as [PFLobbyAddMember](../functions/pflobbyaddmember.md).
  
## Requirements  
  
**Header:** PFLobby.h
  
## See also  
[PFLobby members](../pflobby_members.md)  

  
  
