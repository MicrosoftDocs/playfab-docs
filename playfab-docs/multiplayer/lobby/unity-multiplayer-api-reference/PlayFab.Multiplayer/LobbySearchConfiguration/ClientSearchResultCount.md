---
author: vicodex
title: LobbySearchConfiguration.ClientSearchResultCount
description: LobbySearchConfiguration.ClientSearchResultCount
ms.author: victorku
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/23/2021
---

# LobbySearchConfiguration.ClientSearchResultCount property

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/unity-multiplayer-api-reference/PlayFab.Multiplayer/LobbySearchConfiguration/ClientSearchResultCount)

An optional value which, when specified, will limit the number of results provided in the completion response.

```csharp
public uint? ClientSearchResultCount { get; set; }
```

## Remarks

This value may only be specified when [`FindLobbies`](../PlayFabMultiplayer/FindLobbies.md) is called with a client-entity.

This value can be no higher than `PlayFabMultiplayer.LobbyClientRequestedSearchResultCountUpperLimit`.

When not specified, the limit on the number of search results is service-defined but will be no greater than `PlayFabMultiplayer.LobbyClientRequestedSearchResultCountUpperLimit`.

## See Also

* class [LobbySearchConfiguration](../LobbySearchConfiguration.md)
* namespace [PlayFab.Multiplayer](../../PlayFabMultiplayerSDK.md)

