---
title: player_experiment_variants_changed
author: joelku
description: player_experiment_variants_changed event.
ms.author: joelku
ms.date: 02/19/2026
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# player_experiment_variants_changed

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/Experimentation/player-experiment-variants-changed)

This event is triggered when a player's set of experiment variants is changed.

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|PreviousExperimentVariants|String[]|Previous experiment variant list.|
|ExperimentVariants|String[]|New experiment variant list.|

## Common Properties

[!INCLUDE [common-properties](../../../includes/_common-properties-eventsv1.md)]