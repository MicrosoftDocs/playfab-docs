---
author: vicodex
title: LobbySearchConfiguration class
description: LobbySearchConfiguration members
ms.author: victorku
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/23/2021
---

# Class LobbySearchConfiguration

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/unity-multiplayer-api-reference/PlayFab.Multiplayer/LobbySearchConfiguration/overview)

The configuration structure used to specify how a [`FindLobbies`](PlayFabMultiplayer/FindLobbies.md) operation should be performed.

```csharp
public class LobbySearchConfiguration
```

## Public Members

| name | description |
| --- | --- |
| [LobbySearchConfiguration](LobbySearchConfiguration/LobbySearchConfiguration.md)() | The default constructor. |
| [ClientSearchResultCount](LobbySearchConfiguration/ClientSearchResultCount.md) { get; set; } | An optional value which, when specified, will limit the number of results provided in the completion response. |
| [FilterString](LobbySearchConfiguration/FilterString.md) { get; set; } | The query string used to filter which lobbies are returned in the search results. |
| [FriendsFilter](LobbySearchConfiguration/FriendsFilter.md) { get; } | A filter that, when provided, will constrain the lobby search operation to only those owned by the members of that player's various friend lists. |
| [SortString](LobbySearchConfiguration/SortString.md) { get; set; } | The query string used to sort the lobbies returned in the search results. |

## See Also

* namespace [PlayFab.Multiplayer](../PlayFabMultiplayerSDK.md)
