---
author: raymondcha
title: LobbyServerConnectionStatus
description: LobbyServerConnectionStatus
ms.author: raymondcha
ms.topic: reference
ms.service: azure-playfab
ms.date: 4/19/2024
---

# LobbyServerConnectionStatus enumeration

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/unity-multiplayer-api-reference/PlayFab.Multiplayer/LobbyServerConnectionStatus)

Values representing the current status of the Lobby Server's connection status to the notification service.

```csharp
public enum LobbyServerConnectionStatus : uint
```

## Values

| name | value | description |
| --- | --- | --- |
| NotConnected | `0` | The Lobby Server isn't connected to the notification service. |
| Connected | `1` | The Lobby Server is connected to the notification service. |

## See Also

* namespace [PlayFab.Multiplayer](../PlayFabMultiplayerSDK.md)

