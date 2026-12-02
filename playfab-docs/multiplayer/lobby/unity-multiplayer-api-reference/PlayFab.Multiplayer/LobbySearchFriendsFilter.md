---
author: vicodex
title: LobbySearchFriendsFilter
description: LobbySearchFriendsFilter members
ms.author: victorku
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/23/2021
---

# Class LobbySearchFriendsFilter

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/unity-multiplayer-api-reference/PlayFab.Multiplayer/LobbySearchFriendsFilter/overview)

The filter structure used to limit lobby search results to only those lobbies owned by the player's friends.

```csharp
public class LobbySearchFriendsFilter
```

## Public Members

| name | description |
| --- | --- |
| [IncludeFacebookFriends](LobbySearchFriendsFilter/IncludeFacebookFriends.md) { get; set; } | A flag which includes the player's Facebook friends list if their PlayFab account is linked to their Facebook account. |
| [IncludeSteamFriends](LobbySearchFriendsFilter/IncludeSteamFriends.md) { get; set; } | A flag which includes the player's Steam friends list if their PlayFab account is linked to their Steam account. |
| [IncludeXboxFriendsToken](LobbySearchFriendsFilter/IncludeXboxFriendsToken.md) { get; set; } | An Xbox Live token that, when provided, includes the player's Xbox Live friends list if their PlayFab account is linked to their Xbox Live account. |

## Remarks

Regardless of which external friend lists are included when constructing this filter, friends from the PlayFab friends list will always be included.

## See Also

* namespace [PlayFab.Multiplayer](../PlayFabMultiplayerSDK.md)
