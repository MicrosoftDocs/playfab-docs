---
author: WarrenAlpert
title: Response Status Values
description: Response Status Values
ms.author: waralp
ms.topic: reference
ms.service: azure-playfab
ms.date: 03/10/2022
---

# Response Status

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/real-time-messages/types/response-status)

> [!NOTE]
> The REST and SignalR APIs documented here are more complex than the client
> SDKs. Consider using the
> [Lobby C++ SDK](../../lobby/playfabmultiplayerreference-cpp/pflobby/pflobby_members.md)
> or [Matchmaking C++ SDK](../../lobby/playfabmultiplayerreference-cpp/pfmatchmaking/pfmatchmaking_members.md)
> instead, unless those SDKs don't meet your needs.

Possible values for the **status** member of [SignalR server
method](../signalr-hub.md#server-methods) responses.

## Values

| Value | Description |
| --- | --- |
| **`Success`** |  |
| **`InternalServerError`** | An error occurred in the service. The request can be retried a few times with exponential backoff. |
| **`SharedSessionEntityLimitExceeded`** | An [AddEntityToSession](../server-methods/add-entity-to-session.md) request attempted to add more than `8` entities to the connection. |
| **`UnsupportedEntityType`** | An [AddEntityToSession](../server-methods/add-entity-to-session.md) request attempted to add an entity type other than [title_player_account](../../../live-service-management/game-configuration/entities/available-built-in-entity-types.md#title_player_account) to the session. |
| **`InvalidRequest`** | Fields in the request were invalid. |
| **`Unavailable`** | The service is temporarily unavailable. The request can be retried a few times with exponential backoff. |
| **`TooManyRequests`** | The individual client or title all-up has exceeded its request rate limit, and the request was throttled. The request can be retried a few times with exponential backoff. |

## See also

- Type [EndSessionResponse](end-session-response.md)
- Type [SharedSessionResponse](shared-session-response.md)
- Type [StartOrRecoverSessionResponse](start-or-recover-session-response.md)
- [Real-time messages SignalR Hub](../signalr-hub.md)
- [Real-time messages for Lobby and Matchmaking APIs](../overview.md)
