---
author: vicodex
title: LobbyError.SUCCEEDED
description: LobbyError.SUCCEEDED
ms.author: victorku
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/23/2021
---

# LobbyError.SUCCEEDED method

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/unity-multiplayer-api-reference/PlayFab.Multiplayer/LobbyError/SUCCEEDED)

Generic test for success on any status value (non-negative numbers indicate success).

```csharp
public static bool SUCCEEDED(int error)
```

| parameter | description |
| --- | --- |
| error | Error code of an operation |

## Return Value

True for success on any status value, false othwerwise.

## See Also

* class [LobbyError](../LobbyError.md)
* namespace [PlayFab.Multiplayer](../../PlayFabMultiplayerSDK.md)

