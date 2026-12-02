---
author: vicodex
title: LobbySearchResult
description: LobbySearchResult members
ms.author: victorku
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/23/2021
---

# Class LobbySearchResult

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/unity-multiplayer-api-reference/PlayFab.Multiplayer/LobbySearchResult/overview)

An entry in the collection of lobby search results received upon successful completion of a [`FindLobbies`](PlayFabMultiplayer/FindLobbies.md) operation.

```csharp
public class LobbySearchResult
```

## Public Members

| name | description |
| --- | --- |
| [ConnectionString](LobbySearchResult/ConnectionString.md) { get; } | The connection string of the found lobby. |
| [CurrentMemberCount](LobbySearchResult/CurrentMemberCount.md) { get; } | The current number of members that are present in this lobby. |
| [Friends](LobbySearchResult/Friends.md) { get; } | The friends in the found lobby, if the lobby search was performed with a `LobbySearchFriendsFilter`. |
| [LobbyId](LobbySearchResult/LobbyId.md) { get; } | The ID of the found lobby. |
| [MaxMemberCount](LobbySearchResult/MaxMemberCount.md) { get; } | The maximum number of members that can be present in this lobby. |
| [MembershipLock](LobbySearchResult/MembershipLock.md) { get; } | The current lock state of the found lobby. |
| [OwnerEntity](LobbySearchResult/OwnerEntity.md) { get; } | The current owner of the lobby. |
| [SearchProperties](LobbySearchResult/SearchProperties.md) { get; } | The search properties associated with this lobby. |

## See Also

* namespace [PlayFab.Multiplayer](../PlayFabMultiplayerSDK.md)
