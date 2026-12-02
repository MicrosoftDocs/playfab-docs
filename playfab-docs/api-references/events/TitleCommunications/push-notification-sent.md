---
title: push_notification_sent
author: joannaleecy
description: push_notification_sent event.
ms.author: jenelleb
ms.date: 02/19/2019
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# push_notification_sent

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/TitleCommunications/push-notification-sent)

This event is triggered when a push notification is sent to a player.

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|ErrorMessage|String|The error that occurred if failed.|
|PushNotificationTemplateId|String|The push notification template id.|
|PushNotificationTemplateName|String|The friendly name of the push notification template.|
|Success|Boolean|Whether the push notification was sent successfully.|

## Common Properties

[!INCLUDE [playstream-events-common-properties-v2](../../../includes/_common-properties-eventsv2.md)]
