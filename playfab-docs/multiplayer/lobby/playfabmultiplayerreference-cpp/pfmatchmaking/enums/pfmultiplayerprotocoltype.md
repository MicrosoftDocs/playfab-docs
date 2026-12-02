---
author: ScottMunroMS
title: "PFMultiplayerProtocolType"
description: "The protocol type used for connecting to a PlayFab Multiplayer Server port."
ms.author: scmunro
ms.topic: reference
ms.service: azure-playfab
ms.date: 08/16/2022
---

# PFMultiplayerProtocolType  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/playfabmultiplayerreference-cpp/pfmatchmaking/enums/pfmultiplayerprotocoltype)

The protocol type used for connecting to a PlayFab Multiplayer Server port.    

## Syntax  
  
```cpp
enum class PFMultiplayerProtocolType  : uint32_t  
{  
    Tcp = 0,  
    Udp = 1,  
}  
```  
  
## Constants  
  
| Constant | Description |
| --- | --- |
| Tcp | Transmission Control Protocol |  
| Udp | User Datagram Protocol |  
  
  
## Requirements  
  
**Header:** PFMatchmaking.h
  
## See also  
[PFMatchmaking members](../pfmatchmaking_members.md)  

  
  
