---
title: experiment_updated
author: joelku
description: experiment_updated event.
ms.author: joelku
ms.date: 02/19/2026
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# experiment_updated

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/Experimentation/experiment-updated)

This event is triggered when an experiment is updated.

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|Id|String|The unique identifier of the experiment.|
|Name|String|The friendly name of the experiment.|
|UsesOverrides|Boolean|Specifies whether the experiment uses title data overrides.|
|UsesExclusionGroup|Boolean|Specifies whether the experiment uses an exclusion group.|
|Experiment|[Experiment](../data-types/experiment.md)|The experiment configuration payload.|

## Common Properties

[!INCLUDE [common-properties](../../../includes/_common-properties-eventsv2.md)]