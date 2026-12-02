---
author: vicodex
title: LobbyDataUpdate.MaxMemberCount
description: LobbyDataUpdate.MaxMemberCount
ms.author: victorku
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/23/2021
---

# LobbyDataUpdate.MaxMemberCount property

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/unity-multiplayer-api-reference/PlayFab.Multiplayer/LobbyDataUpdate/MaxMemberCount)

An optional, updated capacity for the number of members in this lobby.

```csharp
public uint? MaxMemberCount { get; set; }
```

## Remarks

This new value must be greater than than the number of members currently in the lobby and less than `LobbyMaxMemberCountUpperLimit`.

This value can only be updated by the current lobby owner.

## See Also

* class [LobbyDataUpdate](../LobbyDataUpdate.md)
* namespace [PlayFab.Multiplayer](../../PlayFabMultiplayerSDK.md)

