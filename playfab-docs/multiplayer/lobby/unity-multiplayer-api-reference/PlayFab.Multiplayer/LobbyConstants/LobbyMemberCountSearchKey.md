---
author: nassosterz-ms
title: Lobby.LobbyMemberCountSearchKey
description: Lobby.LobbyMemberCountSearchKey
ms.author: aterzakis
ms.topic: reference
ms.service: azure-playfab
ms.date: 08/02/2023
---

# LobbyConstants.LobbyMemberCountSearchKey field

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/unity-multiplayer-api-reference/PlayFab.Multiplayer/LobbyConstants/LobbyMemberCountSearchKey)

A special, predefined search key, which can be used in the [`FilterString`](../LobbySearchConfiguration/FilterString.md) filtering and sorting strings to search for lobbies based on the current number of members in the lobby.

```csharp
public static readonly string LobbyMemberCountSearchKey;
```

## Remarks

Example: "lobby/memberCount lt 5"

## See Also

* class [LobbyConstants](../LobbyConstants.md)
* namespace [PlayFab.Multiplayer](../../PlayFabMultiplayerSDK.md)

