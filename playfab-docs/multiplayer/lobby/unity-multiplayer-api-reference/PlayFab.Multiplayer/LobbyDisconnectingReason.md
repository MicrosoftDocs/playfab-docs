---
author: vicodex
title: LobbyDisconnectingReason
description: LobbyDisconnectingReason members
ms.author: victorku
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/23/2021
---

# LobbyDisconnectingReason

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/unity-multiplayer-api-reference/PlayFab.Multiplayer/LobbyDisconnectingReason)

Reasons the client no longer has access to the Lobby.

```csharp
public enum LobbyDisconnectingReason : uint
```

## Values

| name | value | description |
| --- | --- | --- |
| NoLocalMembers | `0` | The client is no longer connected to the lobby because none of the client's local entities are members. |
| LobbyDeleted | `1` | The client is being disconnected from the lobby because the lobby's server owner has deleted the lobby. |

## See Also

* namespace [PlayFab.Multiplayer](../PlayFabMultiplayerSDK.md)
