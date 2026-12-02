---
author: ScottMunroMS
title: "PFLobbyServerJoinConfiguration"
description: "The initial configuration data used when joining a client-owned lobby as a server."
ms.author: scmunro
ms.topic: reference
ms.service: azure-playfab
ms.date: 02/12/2024
---

# PFLobbyServerJoinConfiguration  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/playfabmultiplayerreference-cpp/pflobby/structs/pflobbyserverjoinconfiguration)

The initial configuration data used when joining a client-owned lobby as a server.  

## Syntax  
  
```cpp
struct PFLobbyServerJoinConfiguration {  
    uint32_t serverPropertyCount;  
    const char* const* serverPropertyKeys;  
    const char* const* serverPropertyValues;  
}  
```
  
### Members  
  
**`serverPropertyCount`** &nbsp; uint32_t  
  
The number of initial properties for the server joining the lobby.
  
There may only be ```PFLobbyMaxServerPropertyCount``` concurrent properties at any given time.
  
**`serverPropertyKeys`** &nbsp; const char* const*  
*array of size `serverPropertyCount`*  
  
The keys of the initial properties for the server joining the lobby.
  
**`serverPropertyValues`** &nbsp; const char* const*  
*array of size `serverPropertyCount`*  
  
The values of the initial properties for the server joining the lobby.
  
  
## Requirements  
  
**Header:** PFLobby.h
  
## See also  
[PFLobby members](../pflobby_members.md)  

  
  
