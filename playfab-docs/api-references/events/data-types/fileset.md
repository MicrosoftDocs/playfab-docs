---
title: FileSet
author: joannaleecy
description: FileSet data type.
ms.author: jenelleb
ms.date: 02/19/2019
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# FileSet

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/data-types/fileset)

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|ByteCount|int32|The storage size according to the underlying provider.|
|Checksum|String|The checksum according to the underlying provider.|
|FileName|String|File that was updated.|
|Operation|[OperationTypes](operationtypes.md)|The operation that was performed.|
|PreviousByteCount|int32|The storage size of the old file, if there was one.|
|PreviousChecksum|String|The storage size of the old file, if there was one.|
|PreviousStoragePath|String|The old file's unique storage path that was deleted by this operation, if there was one.|
|StoragePath|String|The unique storage path for this set operation.|



