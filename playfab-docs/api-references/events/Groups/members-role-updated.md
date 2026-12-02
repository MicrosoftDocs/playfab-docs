---
title: members_role_updated
author: joannaleecy
description: members_role_updated event.
ms.author: jenelleb
ms.date: 02/19/2019
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# members_role_updated

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/Groups/members-role-updated)

This event is triggered when existing group members change from one role to another.

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|Members|[EntityKey](../data-types/entitykey.md)[]|Entity keys of all members that were updated with the role.|
|Operation|[OperationTypes](../data-types/operationtypes.md)|The operation that was performed.|
|RoleId|String|Id of the role.|
|RoleName|String|Name of the role.|

## Common Properties

[!INCLUDE [common-properties](../../../includes/_common-properties-eventsv2.md)]