---
author: vicodex
title: PFEntityKey class
description: PFEntityKey members
ms.author: victorku
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/23/2021
---

# Class PFEntityKey

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/unity-multiplayer-api-reference/PlayFab.Multiplayer/PFEntityKey/overview)

PFEntityKey data model. Combined entity type and ID structure which uniquely identifies a single entity.

```csharp
public class PFEntityKey
```

## Public Members

| name | description |
| --- | --- |
| [PFEntityKey](PFEntityKey/PFEntityKey.md)(…) | Initializes a new instance of the [`PFEntityKey`](./PFEntityKey.md) class. Pass in a PlayFabAuthenticationContext *authContext* returned by a PlayFab login method. (2 constructors) |
| [Id](PFEntityKey/Id.md) { get; set; } | Unique ID of the entity. |
| [Type](PFEntityKey/Type.md) { get; set; } | Entity type. See [Available built-in entity types](../../../../live-service-management/game-configuration/entities/available-built-in-entity-types.md). |

## Remarks

For more information about entities, see [Entities]()/data/entities/.

## See Also

* namespace [PlayFab.Multiplayer](../PlayFabMultiplayerSDK.md)
