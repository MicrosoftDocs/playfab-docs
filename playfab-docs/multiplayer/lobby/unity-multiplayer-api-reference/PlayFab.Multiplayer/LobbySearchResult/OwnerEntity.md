---
author: vicodex
title: LobbySearchResult.OwnerEntity
description: LobbySearchResult.OwnerEntity
ms.author: victorku
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/23/2021
---

# LobbySearchResult.OwnerEntity property

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/unity-multiplayer-api-reference/PlayFab.Multiplayer/LobbySearchResult/OwnerEntity)

The current owner of the lobby.

```csharp
public PFEntityKey OwnerEntity { get; }
```

## Remarks

`LobbySearchResult.OwnerEntity` may be null if the lobby doesn't currently have an owner.

## See Also

* class [PFEntityKey](../PFEntityKey.md)
* class [LobbySearchResult](../LobbySearchResult.md)
* namespace [PlayFab.Multiplayer](../../PlayFabMultiplayerSDK.md)

