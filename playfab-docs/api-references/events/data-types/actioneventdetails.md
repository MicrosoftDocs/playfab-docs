---
title: ActionEventDetails
author: joelku
description: ActionEventDetails data type.
ms.author: joelku
ms.date: 02/19/2026
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# ActionEventDetails

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/data-types/actioneventdetails)

Information about the event that triggered the action.

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|Id|String|The ID of the triggering event.|
|FullName|[FullNameObject](fullnameobject.md)|The fully qualified name of the triggering event.|
|Timestamp|DateTime|The server timestamp of the triggering event.|
