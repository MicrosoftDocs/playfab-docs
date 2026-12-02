---
title: Artifact
author: ronnyparedes
description: Artifact data type.
ms.author: ronnyparedes
ms.date: 02/09/2026
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# Artifact

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/data-types/artifact)

Provides details about an exported artifact (e.g Azure blob, Amazon S3 object, etc.)

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|NumberOfEvents|int64|The number of events in the artifact.|
|Path|String|The location in storage where the artifact was written to.|
|SizeInBytes|int64|The size of the artifact in bytes.|
