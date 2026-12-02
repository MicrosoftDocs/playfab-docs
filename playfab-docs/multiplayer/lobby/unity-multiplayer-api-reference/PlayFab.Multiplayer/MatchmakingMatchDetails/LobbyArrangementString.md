---
author: vicodex
title: MatchmakingMatchDetails.LobbyArrangementString
description: MatchmakingMatchDetails.LobbyArrangementString
ms.author: victorku
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/23/2021
---

# MatchmakingMatchDetails.LobbyArrangementString property

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/unity-multiplayer-api-reference/PlayFab.Multiplayer/MatchmakingMatchDetails/LobbyArrangementString)

The lobby arrangement string associated with the match.

```csharp
public string LobbyArrangementString { get; }
```

## Remarks

This connection string can optionally be used with [`JoinArrangedLobby`](../PlayFabMultiplayer/JoinArrangedLobby.md) to join a lobby associated with this match result. The lobby is not created until a user attempts to join it.

## See Also

* class [MatchmakingMatchDetails](../MatchmakingMatchDetails.md)
* namespace [PlayFab.Multiplayer](../../PlayFabMultiplayerSDK.md)

