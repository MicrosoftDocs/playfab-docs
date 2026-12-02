---
author: ScottMunroMS
title: "PFMatchmakingMatchDetails"
description: "The resulting match information found by a completed ticket."
ms.author: scmunro
ms.topic: reference
ms.service: azure-playfab
ms.date: 08/16/2022
---

# PFMatchmakingMatchDetails  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/playfabmultiplayerreference-cpp/pfmatchmaking/structs/pfmatchmakingmatchdetails)

The resulting match information found by a completed ticket.  

## Syntax  
  
```cpp
struct PFMatchmakingMatchDetails {  
    const char* matchId;  
    const PFMatchmakingMatchMember* members;  
    uint32_t memberCount;  
    const char* const* regionPreferences;  
    uint32_t regionPreferenceCount;  
    const char* lobbyArrangementString;  
    const PFMultiplayerServerDetails* serverDetails;  
}  
```
  
### Members  
  
**`matchId`** &nbsp; const char*  
*is null-terminated*  
  
The ID of the match.
  
**`members`** &nbsp; const [PFMatchmakingMatchMember](pfmatchmakingmatchmember.md)*  
  
The users that have been matched together.
  
**`memberCount`** &nbsp; uint32_t  
  
The count of members that have been matched together.
  
**`regionPreferences`** &nbsp; const char* const*  
  
Preferred regions for the match, sorted from most to least preferred.
  
**`regionPreferenceCount`** &nbsp; uint32_t  
  
The count of preferred regions for the match.
  
**`lobbyArrangementString`** &nbsp; const char*  
*is null-terminated*  
  
The lobby arrangement string associated with the match.
  
This connection string can optionally be used with [PFMultiplayerJoinArrangedLobby()](../../pflobby/functions/pfmultiplayerjoinarrangedlobby.md) to join a lobby associated with this match result. The lobby is not created until a user attempts to join it.
  
**`serverDetails`** &nbsp; const [PFMultiplayerServerDetails](pfmultiplayerserverdetails.md)*  
*may be nullptr*  
  
The details of the server associated with this match.
  
This field will be populated if the matchmaking queue associated with the ticket has enabled PlayFab Multiplayer Server allocation.
  
  
## Requirements  
  
**Header:** PFMatchmaking.h
  
## See also  
[PFMatchmaking members](../pfmatchmaking_members.md)  

  
  
