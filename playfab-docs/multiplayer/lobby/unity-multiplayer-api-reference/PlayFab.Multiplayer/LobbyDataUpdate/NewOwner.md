---
author: vicodex
title: LobbyDataUpdate.NewOwner
description: LobbyDataUpdate.NewOwner
ms.author: victorku
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/23/2021
---

# LobbyDataUpdate.NewOwner property

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/unity-multiplayer-api-reference/PlayFab.Multiplayer/LobbyDataUpdate/NewOwner)

An optional, new owner of the lobby.

```csharp
public PFEntityKey NewOwner { get; set; }
```

## Remarks

This value can only be updated under one of the following conditions: ` * The member updating this field is the lobby's current owner ` * The owner migration policy is `LobbyOwnerMigrationPolicy.Manual` and there is currently no owner ` * The owner migration policy is `LobbyOwnerMigrationPolicy.None`

## See Also

* class [PFEntityKey](../PFEntityKey.md)
* class [LobbyDataUpdate](../LobbyDataUpdate.md)
* namespace [PlayFab.Multiplayer](../../PlayFabMultiplayerSDK.md)
