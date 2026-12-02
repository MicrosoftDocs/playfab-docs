---
author: vicodex
title: Lobby.ConnectionString
description: Lobby.ConnectionString
ms.author: victorku
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/23/2021
---

# Lobby.ConnectionString property

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/unity-multiplayer-api-reference/PlayFab.Multiplayer/Lobby/ConnectionString)

Gets the default connection string associated with the lobby.

```csharp
public string ConnectionString { get; }
```

## Return Value

The default connection string associated with the lobby.

## Remarks

If this lobby object was created by calling [`CreateAndJoinLobby`](../PlayFabMultiplayer/CreateAndJoinLobby.md), this method will return null until [`ProcessLobbyStateChanges`](../PlayFabMultiplayer/ProcessLobbyStateChanges.md) provides a successful [`OnLobbyCreateAndJoinCompleted`](../PlayFabMultiplayer/OnLobbyCreateAndJoinCompleted.md). If this lobby object was created by calling [`JoinLobby`](../PlayFabMultiplayer/JoinLobby.md), this method will return null until [`ProcessLobbyStateChanges`](../PlayFabMultiplayer/ProcessLobbyStateChanges.md) provides a successful [`OnLobbyJoinCompleted`](../PlayFabMultiplayer/OnLobbyJoinCompleted.md).

## See Also

* class [Lobby](../Lobby.md)
* namespace [PlayFab.Multiplayer](../../PlayFabMultiplayerSDK.md)
