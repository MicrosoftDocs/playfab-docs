---
author: vicodex
title: MatchUser struct
description: MatchUser members
ms.author: victorku
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/23/2021
---

# MatchUser structure

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/unity-multiplayer-api-reference/PlayFab.Multiplayer/MatchUser/overview)

A member of a match result.

```csharp
public struct MatchUser
```

## Public Members

| name | description |
| --- | --- |
| [MatchUser](MatchUser/MatchUser.md)(…) | Initializes a new instance of the [`MatchUser`](./MatchUser.md) struct. (2 constructors) |
| [LocalUser](MatchUser/LocalUser.md) { get; set; } | The local user to join to the ticket. |
| [LocalUserJsonAttributesJSON](MatchUser/LocalUserJsonAttributesJSON.md) { get; set; } | The local user attributes as JSON string. There should be one attribute string for each local user. Each attribute string should either be an empty string or a serialized JSON object. For example, `{"player_color":"blue","player_role":"tank"}`. |
| [TeamId](MatchUser/TeamId.md) { get; set; } | The team ID assigned to this match member. May be empty if the matchmaking queue doesn't use team rules. |

## See Also

* namespace [PlayFab.Multiplayer](../PlayFabMultiplayerSDK.md)
