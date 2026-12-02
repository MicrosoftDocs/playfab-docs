---
title: role_updated
author: joannaleecy
description: role_updated event.
ms.author: jenelleb
ms.date: 02/19/2019
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# role_updated

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/Groups/role-updated)

This event is triggered when a group role is updated.

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|Operation|[OperationTypes](../data-types/operationtypes.md)|The operation that was performed.|
|PreviousRoleName|String|Previous name of the role.|
|RoleId|String|Id of the role to update.|
|RoleName|String|New name of the role.|

## Common Properties

[!INCLUDE [common-properties](../../../includes/_common-properties-eventsv2.md)]