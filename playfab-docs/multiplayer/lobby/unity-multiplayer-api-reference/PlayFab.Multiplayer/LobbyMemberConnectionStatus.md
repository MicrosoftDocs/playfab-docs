---
author: nassosterz-ms
title: LobbyMemberConnectionStatus
description: Values representing the current status of a member's connection status to the notification service
ms.author: aterzakis
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/12/2022
---

# LobbyMemberConnectionStatus

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/unity-multiplayer-api-reference/PlayFab.Multiplayer/LobbyMemberConnectionStatus)

Values representing the current status of a member's connection status to the notification service.

```csharp
public enum LobbyMemberConnectionStatus : uint
```

## Values

| name | value | description |
| --- | --- | --- |
| NotConnected | `0` | The lobby member is not connected to the notification service. |
| Connected | `1` | The lobby member is connected to the notification service. |

## See Also

* namespace [PlayFab.Multiplayer](../PlayFabMultiplayerSDK.md)

