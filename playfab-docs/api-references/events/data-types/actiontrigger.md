---
title: ActionTrigger
author: joelku
description: ActionTrigger data type.
ms.author: joelku
ms.date: 02/19/2026
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# ActionTrigger

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/data-types/actiontrigger)

Information about the trigger that initiated the action.

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|RuleId|String|The ID of the rule that triggered the action.|
|RuleName|String|The friendly name of the rule that triggered the action.|
|Timestamp|DateTime|The server time when the rule was evaluated.|
|ActionIndex|int32|The position of the action within the rule, starting from 0.|
|ActionId|String|The ID of the action.|
|ActionName|String|The friendly name of the action.|
|ActionType|[ActionType](actiontype.md)|The type of the action.|
