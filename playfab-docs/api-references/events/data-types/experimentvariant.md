---
title: ExperimentVariant
author: joelku
description: ExperimentVariant data type.
ms.author: joelku
ms.date: 02/19/2026
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# ExperimentVariant

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/data-types/experimentvariant)

A variant within an experiment.

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|Id|String|The unique identifier of the variant.|
|Name|String|The name of the variant.|
|TrafficPercentage|int32|The percentage (0 to 100) of players in the experiment that will see this variant.|
|IsControl|Boolean|Specifies if variant is the control for the experiment.|
|TitleDataOverrideLabel|String|The title data override label.|
|Variables|[ExperimentVariable](experimentvariable.md)[]|The variables returned by this variant.|
