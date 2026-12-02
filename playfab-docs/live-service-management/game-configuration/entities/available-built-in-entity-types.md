---
title: Available Built-In Entity Types
author: joannaleecy
description: Lists all of the available built-in Entity types.
ms.author: jenelleb
ms.date: 08/28/2026
ms.topic: article
ms.service: azure-playfab
keywords: playfab, data, entities
ms.localizationpriority: medium
---

# Available built-in entity types

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/live-service-management/game-configuration/entities/available-built-in-entity-types)

This topic describes the available entity types that you can use to construct an [EntityKey](../../../api-references/events/data-types/entitykey.md).

Entity keys identify entities in most of the newer API methods.

You use the value of the `EntityKey.Type` field to determine the type of value to set in the `ID` field.

> [!NOTE]
> Entity keys are *case sensitive*.

## namespace

The `namespace` entity represents the cross-title player identity and shared-data scope. By default, it spans all titles in a studio. The Publisher ID identifies this namespace; **publisher** is the older API term for the same scope. The namespace is distinct from the studio, which is an administrative grouping. For more information, see [PlayFab concepts](../../../get-started/concepts.md#studios-namespaces-and-titles).

> [!NOTE]
> Changes to this entity are *not* reflected in real time.

Set the `ID` field to your game's **Publisher ID**. To retrieve your **Publisher ID**:

- Sign in to [Game Manager](https://developer.playfab.com/).
- In the upper left-hand corner of **Game Manager**, select the gear icon.
- Select **Title Settings**.
- Select **API Features**.
- The **Publisher ID**, which is also the namespace ID, is displayed in the **API ACCESS** section.

## title

The `title` entity represents the global information scoped to one title. A title is an isolated PlayFab resource for a game or game environment.

> [!NOTE]
> Changes to this entity are *not* reflected in real time.

Set the `ID` field to your game's **Title ID**. To retrieve the **Title ID**:

- Sign in to [Game Manager](https://developer.playfab.com/).
- In the upper left-hand corner of **Game Manager**, select the gear icon.
- Select **Title Settings**.
- Select **API Features**.
- The **Title ID** is displayed in the **API ACCESS** section.

## master_player_account

The `master_player_account` is a player entity that is shared by all titles associated to a given namespace.

Set the `ID` field to the `LoginResult.PlayFabId` from the classic API. To retrieve the `LoginResult`, call one of the login methods in [Client Authentication](xref:titleid.playfabapi.com.client.authentication).

## title_player_account

For most developers, `title_player_account` represents the player in the most traditional way.

Set the `ID` field to `LoginResult.EntityToken.Entity.Id` in the client API, or `GetEntityTokenResponse.Entity.Id` in the authentication API.

To retrieve the `LoginResult`, call one of the login methods in [Client Authentication](xref:titleid.playfabapi.com.client.authentication).
To retrieve the `GetEntityTokenResponse`, call [Get Entity Token](xref:titleid.playfabapi.com.authentication.authentication.getentitytoken).

## character

The `character` entity is a sub-entity of `title_player_account`, and is a direct mirror of [Characters in the Classic APIs](xref:titleid.playfabapi.com.client.characters.getalluserscharacters).

Set the `ID` field to any `characterId` from `result.Characters[i].CharacterId`.

## group

The `group` entity is a container  for other entities. It's currently limited to players and characters.

Set the `ID` field to the `result.Group.Id` if you're creating a group, or the `result.Groups[i].Group.Id` when [listing your memberships](xref:titleid.playfabapi.com.groups.groups.listmembership).

## game_server 

The `game_server` entity is a unique entity used by game servers primarily for use in the Matchmaking and Lobby features. Future scenarios may be added to support other PlayFab features. 

This entity gives game servers their own identity which is useful to uniquely identify them for subscribing to real-time updates for Matchmaking and Lobby, as well as supporting specific features like Lobby owner migration.

To authenticate as a `game_server` entity, call the API [AuthenticateGameServerWithCustomId](xref:titleid.playfabapi.com.authentication.authentication.authenticategameserverwithcustomid) as a title entity and retrieve the `game_server` entity key and token pair. Use this entity key when using the PlayFab Multiplayer SDK with [PFMultiplayerSetEntityToken](../../../multiplayer/lobby/playfabmultiplayerreference-cpp/pfmultiplayer/functions/pfmultiplayersetentitytoken.md). 
