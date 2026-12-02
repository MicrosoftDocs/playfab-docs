---
author: vicodex
title: LobbyMembershipLock
description: LobbyMembershipLock members
ms.author: victorku
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/23/2021
---

# LobbyMembershipLock

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/unity-multiplayer-api-reference/PlayFab.Multiplayer/LobbyMembershipLock)

Values representing the state of the lobby's membership lock.

```csharp
public enum LobbyMembershipLock : uint
```

## Values

| name | value | description |
| --- | --- | --- |
| Unlocked | `0` | Lobby membership is unlocked. New members will not be prevented from joining. |
| Locked | `1` | Lobby membership is locked. New members will be prevented from joining. |

## See Also

* namespace [PlayFab.Multiplayer](../PlayFabMultiplayerSDK.md)
