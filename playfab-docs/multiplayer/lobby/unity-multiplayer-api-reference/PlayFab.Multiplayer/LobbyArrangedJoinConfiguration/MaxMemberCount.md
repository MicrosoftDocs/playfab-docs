---
author: vicodex
title: LobbyArrangedJoinConfiguration.MaxMemberCount
description: LobbyArrangedJoinConfiguration.MaxMemberCount
ms.author: victorku
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/23/2021
---

# LobbyArrangedJoinConfiguration.MaxMemberCount property

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/unity-multiplayer-api-reference/PlayFab.Multiplayer/LobbyArrangedJoinConfiguration/MaxMemberCount)

The maximum number of members allowed in the lobby, if joiner is the first member in the lobby.

```csharp
public uint MaxMemberCount { get; set; }
```

## Remarks

This value must be at least `PlayFabMultiplayer.LobbyMaxMemberCountLowerLimit` and no more than `PlayFabMultiplayer.LobbyMaxMemberCountUpperLimit`.

If a client would violate this limit by calling [`JoinLobby`](../PlayFabMultiplayer/JoinLobby.md) or [`AddMember`](../Lobby/AddMember.md), the operation will fail asynchronously.

## See Also

* class [LobbyArrangedJoinConfiguration](../LobbyArrangedJoinConfiguration.md)
* namespace [PlayFab.Multiplayer](../../PlayFabMultiplayerSDK.md)

