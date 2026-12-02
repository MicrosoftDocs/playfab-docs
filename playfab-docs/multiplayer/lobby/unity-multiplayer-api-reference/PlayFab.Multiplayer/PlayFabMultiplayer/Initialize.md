---
author: vicodex
title: PlayFabMultiplayer.Initialize
description: PlayFabMultiplayer.Initialize
ms.author: victorku
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/23/2021
---

# PlayFabMultiplayer.Initialize method

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/unity-multiplayer-api-reference/PlayFab.Multiplayer/PlayFabMultiplayer/Initialize)

Initializes an instance of the PlayFab Multiplayer library.

```csharp
public static void Initialize()
```

## Remarks

Initialize() cannot be called again without a subsequent [`Uninitialize`](Uninitialize.md) call.

Every call to Initialize() should have a corresponding Uninitialize() call.

The playFabTitleId is read from PlayFab's static PlayFabSettings asset. It can be changed Using Unity menu, PlayFab &#x7C; MakePlayFabSharedSettings menu. It must be the same PlayFab Title ID used to acquire the PlayFab Entity Keys and Entity Tokens that will be passed to [`SetEntityToken`](SetEntityToken.md).

## See Also

* method [Uninitialize](Uninitialize.md)
* class [PlayFabMultiplayer](../PlayFabMultiplayer.md)
* namespace [PlayFab.Multiplayer](../../PlayFabMultiplayerSDK.md)

