---
author: vicodex
title: PlayFabMultiplayerManager.Get().SendChatMessageToAllPlayers
description: Broadcasts a text message to all players.
ms.author: victorku
ms.topic: reference
ms.service: azure-playfab
ms.date: 06/22/2020
---

# SendChatMessageToAllPlayers

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/networking/unity-party-api-reference/classes/playfabmultiplayermanager/methods/partyunitysendchatmessagetoallplayers)

Broadcasts a text message to all players. This API sends a message such that it is guaranteed to arrive and in sequential order.

## Syntax

```csharp
public void PlayFabMultiplayerManager.Get().SendChatMessageToAllPlayers(string message);
```

### Parameters

**message** string

The contents of the chat message.

## Remarks

```csharp
PlayFabMultiplayerManager playFabMultiplayerManager = PlayFabMultiplayerManager.Get();
playFabMultiplayerManager.SendChatMessageToAllPlayers("Hello");
```

## Return value

None.
