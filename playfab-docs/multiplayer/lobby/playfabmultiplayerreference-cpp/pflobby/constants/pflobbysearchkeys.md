---
author: ScottMunroMS
title: "PFLobby Search Keys"
description: "Values representing predefined search keys."
ms.author: scmunro
ms.topic: reference
ms.service: azure-playfab
ms.date: "11/13/2026"
---

# PFLobby Search Keys

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/playfabmultiplayerreference-cpp/pflobby/constants/pflobbysearchkeys)

Values representing the lobby's predefined search keys.

## Syntax

```cpp
constexpr char PFLobbyMemberCountSearchKey[] = "lobby/memberCount";
constexpr char PFLobbyMemberCountRemainingSearchKey[] = "lobby/memberCountRemaining";
constexpr char PFLobbyAmMemberSearchKey[] = "lobby/amMember";
constexpr char PFLobbyAmOwnerSearchKey[] = "lobby/amOwner";
constexpr char PFLobbyMembershipLockSearchKey[] = "lobby/membershipLock";

#ifdef PFMULTIPLAYER_INCLUDE_SERVER_APIS
constexpr char PFLobbyAmServerSearchKey[] = "lobby/amServer";
#endif // PFMULTIPLAYER_INCLUDE_SERVER_APIS
```

## Constants

| Constant | Description | Example |
| --- | --- | --- |
| PFLobbyMemberCountSearchKey | A special, predefined search key that can be used in the [PFLobbySearchConfiguration](../structs/pflobbysearchconfiguration.md) filtering and sorting strings to search for lobbies based on the current number of members in the lobby. | "lobby/memberCount lt 5" |
| PFLobbyMemberCountRemainingSearchKey | A special, predefined search key that can be used in the [PFLobbySearchConfiguration](../structs/pflobbysearchconfiguration.md) filtering and sorting strings to search for lobbies based on the number of remaining members who can join the lobby. | "lobby/memberCountRemaining gt 0" |
| PFLobbyAmMemberSearchKey | A special, predefined search key that can be used in the [PFLobbySearchConfiguration](../structs/pflobbysearchconfiguration.md) filtering string to search for lobbies that you are currently a member of. | "lobby/amMember eq true" |
| PFLobbyAmOwnerSearchKey | A special, predefined search key that can be used in the [PFLobbySearchConfiguration](../structs/pflobbysearchconfiguration.md) filtering string to search for lobbies that you own. | "lobby/amOwner eq true" |
| PFLobbyMembershipLockSearchKey | A special, predefined search key that can be used in the [PFLobbySearchConfiguration](../structs/pflobbysearchconfiguration.md) filtering string to search for lobbies with a specific lock state. | "lobby/membershipLock eq 'Unlocked'" |
| `PFLobbyAmServerSearchKey` | A special, predefined search key that can be used in the [PFLobbySearchConfiguration](../structs/pflobbysearchconfiguration.md) filtering string to search for lobbies that the server has joined but does not own. To use this key, define `PFMULTIPLAYER_INCLUDE_SERVER_APIS` before you include `PFLobby.h`. This key isn't valid in client queries. | `lobby/amServer eq true` |

## Requirements

**Header:** PFLobby.h

## See also
[PFLobbySearchConfiguration](../structs/pflobbysearchconfiguration.md)
