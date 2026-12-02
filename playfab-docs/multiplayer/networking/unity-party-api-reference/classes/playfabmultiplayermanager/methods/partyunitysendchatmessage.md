---
author: vicodex
title: PlayFabMultiplayerManager.Get().SendChatMessage
description: Sends a chat message to a specific list of players.
ms.author: victorku
ms.topic: reference
ms.service: azure-playfab
ms.date: 06/22/2020
---

# SendChatMessage

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/networking/unity-party-api-reference/classes/playfabmultiplayermanager/methods/partyunitysendchatmessage)

Sends a chat message to a specific list of players (recipients).

## Syntax

```csharp
public void PlayFabMultiplayerManager.Get().SendChatMessage(string message, IEnumerable<PlayFabPlayer> recipients, DeliveryOption TBD);
```

### Parameters

**message**  string

The contents of the chat message.

**recipients** IEnumerable\<PlayFabPlayer>

The recipients of the chat message.

**TBD** DeliveryOption

## Remarks

```csharp
PlayFabMultiplayerManager playFabMultiplayerManager = PlayFabMultiplayerManager.Get();
PlayFabMultiplayerManager.Get().SendChatMessage("Hello", targetPlayers, DeliveryOption.Guaranteed);
```

### Return value

None.
