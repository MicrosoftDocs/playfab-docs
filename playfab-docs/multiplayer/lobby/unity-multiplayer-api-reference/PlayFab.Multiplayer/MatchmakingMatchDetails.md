---
author: vicodex
title: MatchmakingMatchDetails
description: MatchmakingMatchDetails members
ms.author: victorku
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/23/2021
---

# MatchmakingMatchDetails class

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/unity-multiplayer-api-reference/PlayFab.Multiplayer/MatchmakingMatchDetails/overview)

The resulting match information found by a completed ticket.

```csharp
public class MatchmakingMatchDetails
```

## Public Members

| name | description |
| --- | --- |
| [LobbyArrangementString](MatchmakingMatchDetails/LobbyArrangementString.md) { get; } | The lobby arrangement string associated with the match. |
| [MatchId](MatchmakingMatchDetails/MatchId.md) { get; } | The ID of the match. |
| [Members](MatchmakingMatchDetails/Members.md) { get; } | The members that have been matched together. |
| [RegionPreferences](MatchmakingMatchDetails/RegionPreferences.md) { get; } | Preferred regions for the match, sorted from most to least preferred. |
| [ServerDetails](MatchmakingMatchDetails/ServerDetails.md) { get; } | The details of the server associated with this match. |

## See Also

* namespace [PlayFab.Multiplayer](../PlayFabMultiplayerSDK.md)
