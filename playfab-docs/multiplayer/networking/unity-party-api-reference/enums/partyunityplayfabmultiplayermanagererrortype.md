---
author: vicodex
title: PlayFabMultiplayerManagerErrorType
description: The types of errors PlayFabMultiplayerManager can raise.
ms.author: victorku
ms.topic: reference
ms.service: azure-playfab
ms.date: 06/22/2020
---

# PlayFabMultiplayerManagerErrorType

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/networking/unity-party-api-reference/enums/partyunityplayfabmultiplayermanagererrortype)

The types of errors `PlayFabMultiplayerManager` can raise.

## Syntax

```csharp
public enum PlayFabMultiplayerManagerErrorType
{
    Unknown,
    Error,
    NetworkCreateError,
    NetworkJoinError,
    NetworkLeaveError
}
```

### Constants

| **Constant** | **Description** |
| --- | --- |
| **Unknown** | The type of error is unknown. |
| **Error** | The error is a generic error. |
| **NetworkCreateError** | The error is related to creating a network. |
| **NetworkJoinError** | The error is related to joining a network. |
| **NetworkLeaveError** | The error is related to leaving a network. |