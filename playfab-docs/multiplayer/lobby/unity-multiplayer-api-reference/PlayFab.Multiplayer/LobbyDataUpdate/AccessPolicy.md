---
author: vicodex
title: LobbyDataUpdate.AccessPolicy
description: LobbyDataUpdate.AccessPolicy
ms.author: victorku
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/23/2021
---

# LobbyDataUpdate.AccessPolicy property

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/unity-multiplayer-api-reference/PlayFab.Multiplayer/LobbyDataUpdate/AccessPolicy)

An optional, updated access policy for this lobby.

```csharp
public LobbyAccessPolicy? AccessPolicy { get; set; }
```

## Remarks

This value can only be updated by the current lobby owner.

## See Also

* enum [LobbyAccessPolicy](../LobbyAccessPolicy.md)
* class [LobbyDataUpdate](../LobbyDataUpdate.md)
* namespace [PlayFab.Multiplayer](../../PlayFabMultiplayerSDK.md)

