---
author: nassosterz-ms
title: LobbyConstants.LobbyAmMemberSearchKey
description: Lobby.LobbyAmMemberSearchKey
ms.author: aterzakis
ms.topic: reference
ms.service: azure-playfab
ms.date: 08/02/2023
---

# LobbyConstants.LobbyAmMemberSearchKey field

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/unity-multiplayer-api-reference/PlayFab.Multiplayer/LobbyConstants/LobbyAmMemberSearchKey)

A special, predefined search key, which can be used in the [`FilterString`](../LobbySearchConfiguration/FilterString.md) filtering string to search for lobbies that you're currently a member of.

```csharp
public static readonly string LobbyAmMemberSearchKey;
```

## Remarks

Example: "lobby/amMember eq true"

## See Also

* class [LobbyConstants](../LobbyConstants.md)
* namespace [PlayFab.Multiplayer](../../PlayFabMultiplayerSDK.md)

