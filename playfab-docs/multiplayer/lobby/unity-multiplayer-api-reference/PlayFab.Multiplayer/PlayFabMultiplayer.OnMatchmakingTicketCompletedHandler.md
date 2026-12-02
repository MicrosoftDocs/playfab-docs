---
author: vicodex
title: PlayFabMultiplayer.OnMatchmakingTicketCompletedHandler
description: PlayFabMultiplayer.OnMatchmakingTicketCompletedHandler
ms.author: victorku
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/23/2021
---

# PlayFabMultiplayer.OnMatchmakingTicketCompletedHandler delegate

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/)

Handler for when a matchmaking ticket status has changed.

```csharp
public delegate void OnMatchmakingTicketCompletedHandler(MatchmakingTicket ticket, int result);
```

| parameter | description |
| --- | --- |
| ticket | The matchmaking ticket whose status changed. |
| result | Indicates whether the ticket found a match or provides the high-level reason that it failed. |

## See Also

* class [MatchmakingTicket](MatchmakingTicket.md)
* class [PlayFabMultiplayer](./PlayFabMultiplayer.md)
* namespace [PlayFab.Multiplayer](../PlayFabMultiplayerSDK.md)

