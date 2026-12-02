---
title: email_sent
author: ronnyparedes
description: email_sent event.
ms.author: ronnyparedes
ms.date: 02/09/2026
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# email_sent

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/TitleCommunications/email-sent)

This event is triggered when an email is sent to a player.

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|EmailName|String|The name of the player's contact email.|
|EmailTemplateId|String|The email template id.|
|EmailTemplateName|String|The friendly name of the Template.|
|ErrorMessage|String|The error that occurred if failed.|
|Succeeded|Boolean|Whether the email was sent successfully.|

## Common Properties

[!INCLUDE [playstream-events-common-properties-v2](../../../includes/_common-properties-eventsv2.md)]
