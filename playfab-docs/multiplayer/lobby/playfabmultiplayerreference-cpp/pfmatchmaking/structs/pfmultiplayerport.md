---
author: ScottMunroMS
title: "PFMultiplayerPort"
description: "A port used by a PlayFab Multiplayer Server."
ms.author: scmunro
ms.topic: reference
ms.service: azure-playfab
ms.date: 08/16/2022
---

# PFMultiplayerPort  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/playfabmultiplayerreference-cpp/pfmatchmaking/structs/pfmultiplayerport)

A port used by a PlayFab Multiplayer Server.  

## Syntax  
  
```cpp
struct PFMultiplayerPort {  
    const char* name;  
    uint32_t num;  
    PFMultiplayerProtocolType protocol;  
}  
```
  
### Members  
  
**`name`** &nbsp; const char*  
*is null-terminated*  
  
The name of the port as specified in the PlayFab Game Manager server settings.
  
**`num`** &nbsp; uint32_t  
  
The number for the port.
  
**`protocol`** &nbsp; [PFMultiplayerProtocolType](../enums/pfmultiplayerprotocoltype.md)  
  
The protocol for the port.
  
  
## Requirements  
  
**Header:** PFMatchmaking.h
  
## See also  
[PFMatchmaking members](../pfmatchmaking_members.md)  

  
  
