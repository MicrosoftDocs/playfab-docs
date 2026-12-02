---
author: vicodex
title: OnDataMessageNoCopyReceived
description: The OnDataMessageNoCopyReceived event occurs when a data message is received.
ms.author: victorku
ms.topic: reference
ms.service: azure-playfab
ms.date: 06/22/2020
---

# OnDataMessageNoCopyReceived

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/networking/unity-party-api-reference/classes/playfabmultiplayermanager/events/partyunityondatamessagenocopyreceived)

Occurs when a data message is received.

## Arguments

### sender (object)

The class that raised the event.

### from (PlayFabPlayer)

The player who sent the message.

### buffer (IntPtr)

The data contents of the message.
