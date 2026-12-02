---
author: vicodex
title: LobbyArrangedJoinConfiguration.OwnerMigrationPolicy
description: LobbyArrangedJoinConfiguration.OwnerMigrationPolicy
ms.author: victorku
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/23/2021
---

# LobbyArrangedJoinConfiguration.OwnerMigrationPolicy property

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/unity-multiplayer-api-reference/PlayFab.Multiplayer/LobbyArrangedJoinConfiguration/OwnerMigrationPolicy)

The owner migration policy for the lobby, if the joiner is the first member in the lobby.

```csharp
public LobbyOwnerMigrationPolicy OwnerMigrationPolicy { get; set; }
```

## Remarks

This value cannot be set to `LobbyOwnerMigrationPolicy.Server`.

## See Also

* enum [LobbyOwnerMigrationPolicy](../LobbyOwnerMigrationPolicy.md)
* class [LobbyArrangedJoinConfiguration](../LobbyArrangedJoinConfiguration.md)
* namespace [PlayFab.Multiplayer](../../PlayFabMultiplayerSDK.md)

