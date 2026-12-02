---
author: jasonsandlin
title: "PFMultiplayerServerConnectedPlayer"
description: "PFMultiplayerServerConnectedPlayer data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFMultiplayerServerConnectedPlayer  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfmultiplayerservertypes/structs/pfmultiplayerserverconnectedplayer)

PFMultiplayerServerConnectedPlayer data model.  

## Syntax  
  
```cpp
typedef struct PFMultiplayerServerConnectedPlayer {  
    const char* playerId;  
} PFMultiplayerServerConnectedPlayer;  
```
  
### Members  
  
**`playerId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The player ID of the player connected to the multiplayer server.
  
  
## Requirements  
  
**Header:** PFMultiplayerServerTypes.h
  
## See also  
[PFMultiplayerServerTypes members](../pfmultiplayerservertypes_members.md)  

  
  
