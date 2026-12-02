---
title: Use entity objects to store player data
author: joannaleecy
description: Describes how to set and read an entity object.
ms.author: jenelleb
ms.date: 10/26/2018
ms.topic: article
ms.service: azure-playfab
keywords: playfab, data, entities, accounts
ms.localizationpriority: medium
---

# Use entity objects to store player data

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/live-service-management/game-configuration/entities/entity-objects)

Entity objects allow you to read and write small JSON-serializable objects attached to an entity. All entity types support the same `GetObjects` and `SetObjects` methods.

The examples that are shown below demonstrate setting and reading an `Object` on a `title_player_account`.

```csharp
var data = new Dictionary<string, object>()
{
    {"Health", 100},
    {"Mana", 10000}
};
var dataList = new List<SetObject>()
{
    new SetObject()
    {
        ObjectName = "PlayerData",
        DataObject = data
    },
    // A free-tier customer may store up to 3 objects on each entity
};
PlayFabDataAPI.SetObjects(new SetObjectsRequest()
{
    Entity = new EntityKey {Id = entityId, Type = entityType}, // Saved from GetEntityToken, or a specified key created from a titlePlayerId, CharacterId, etc
    Objects = dataList,
}, (setResult) => {
    Debug.Log(setResult.ProfileVersion);
}, OnPlayFabError);
```

```csharp
var getRequest = new GetObjectsRequest {Entity = new EntityKey {Id = entityId, Type = entityType}};
PlayFabDataAPI.GetObjects(getRequest,
    result => { var objs = result.Objects; },
    OnPlayFabError
);
```

## Game Manager and entities

The Game Manager allows you to manipulate objects and files for players. The player overview has been updated to show both the title player and master player account information.

![Game Manager - Entities - Player overview](media/tutorials/game-manager-entities-player-overview.png)  

In addition, files and objects now have their own sections in the **Players** tab.

![Game Manager - Entities - Player Files and Objects](media/tutorials/game-manager-entities-player-files.png)  

## Related features

Entity objects and files are used across several PlayFab features, each scoped to a different entity type:

| Feature | Entity types | Use case |
|---------|-------------|----------|
| [Game Server Configuration](../index.md) | `game_server` | Server-side settings and server-authoritative data |
| [Title Data](../titledata/index.md) | `namespace`, `title` | Global key/value configuration shared across all players |
| [Player Data](../../../player-progression/player-data/index.md) | `title_player_account`, `master_player_account`, `character` | Per-player profile, progress, and preference storage |
| [Groups](../../../community/associations/groups/index.md) | `group` | Data shared within a player group or guild |
