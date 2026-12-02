---
title: title_started_task
author: joannaleecy
description: title_started_task event.
ms.author: jenelleb
ms.date: 02/19/2019
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# title_started_task

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/Extension/title-started-task)

This event is triggered when a task is scheduled to run.

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|DeveloperId|String||
|Parameter|object|Parameter of the scheduled task|
|ScheduledByUserId|String|ID of user who manually scheduled the task, null if scheduled automatically|
|ScheduledTask|[NameIdentifier](../data-types/nameidentifier.md)|Identity of the scheduled task|
|TaskInstanceId|String|ID of the running instance of the task|
|TaskType|String|Type of the scheduled task|
|UserId|String||

## Common Properties

[!INCLUDE [common-properties](../../../includes/_common-properties-eventsv1.md)]
