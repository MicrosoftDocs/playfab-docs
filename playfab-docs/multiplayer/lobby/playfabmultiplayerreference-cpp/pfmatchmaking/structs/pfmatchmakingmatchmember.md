---
author: ScottMunroMS
title: "PFMatchmakingMatchMember"
description: "A member of a match result."
ms.author: scmunro
ms.topic: reference
ms.service: azure-playfab
ms.date: 03/15/2022
---

# PFMatchmakingMatchMember  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/playfabmultiplayerreference-cpp/pfmatchmaking/structs/pfmatchmakingmatchmember)

A member of a match result.  

## Syntax  
  
```cpp
struct PFMatchmakingMatchMember {  
    PFEntityKey entityKey;  
    const char* teamId;  
    const char* attributes;  
}  
```
  
### Members  
  
**`entityKey`** &nbsp; [PFEntityKey](../../pfmultiplayer/pfentitykey_clientsdk.md)  
  
The Entity Key for this match member.
  
**`teamId`** &nbsp; const char*  
*is null-terminated*  
  
The team ID assigned to this match member.
  
May be empty if the matchmaking queue doesn't use team rules.
  
**`attributes`** &nbsp; const char*  
*is null-terminated*  
  
The attributes for this user in serialized JSON format.
  
  
## Requirements  
  
**Header:** PFMatchmaking.h
  
## See also  
[PFMatchmaking members](../pfmatchmaking_members.md)  

  
  
