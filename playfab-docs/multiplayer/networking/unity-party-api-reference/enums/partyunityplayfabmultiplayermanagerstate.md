---
author: vicodex
title: PlayFabMultiplayerManagerState
description: The possible states that PlayFabMultiplayerManager can be in.
ms.author: victorku
ms.topic: reference
ms.service: azure-playfab
ms.date: 06/22/2020
---

# PlayFabMultiplayerManagerState

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/networking/unity-party-api-reference/enums/partyunityplayfabmultiplayermanagerstate)

The possible states that `PlayFabMultiplayerManager` can be in.

## Syntax

```csharp
public enum PlayFabMultiplayerManagerState
{
    NotInitialized,
    Initialized,
    ConnectingToNetwork,
    ConnectedToNetwork
}
```

## Constants

| **Constant** | **Description** |
| --- | --- |
| **NotInitialized** | PlayFabMultiplayerManager is not initialized. |
| **Initialized** | PlayFabMultiplayerManager is initialized, but not connected to a network. |
| **ConnectingToNetwork** | PlayFabMultiplayerManager is initialized and in the process of connecting to a network. |
| **ConnectedToNetwork** | PlayFabMultiplayerManager is initialized and connected to a network. At this point messages can be sent and received. |
