---
author: nassosterz-ms
title: MatchmakingMatchDetails.ServerDetails
description: MatchmakingMatchDetails.ServerDetails
ms.author: aterzakis
ms.topic: reference
ms.service: azure-playfab
ms.date: 08/18/2022
---

# MatchmakingMatchDetails.ServerDetails property

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/unity-multiplayer-api-reference/PlayFab.Multiplayer/MatchmakingMatchDetails/ServerDetails)

The details of the server associated with this match.

```csharp
public MultiplayerServerDetails ServerDetails { get; }
```

## Remarks

This field will be populated if the matchmaking queue associated with the ticket has enabled PlayFab Multiplayer Server allocation.

## See Also

* class [MultiplayerServerDetails](../MultiplayerServerDetails.md)
* class [MatchmakingMatchDetails](../MatchmakingMatchDetails.md)
* namespace [PlayFab.Multiplayer](../../PlayFabMultiplayerSDK.md)

