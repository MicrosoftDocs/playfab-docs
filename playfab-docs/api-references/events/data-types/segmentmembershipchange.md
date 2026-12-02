---
title: SegmentMembershipChange
author: joannaleecy
description: SegmentMembershipChange data type.
ms.author: jenelleb
ms.date: 02/19/2019
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# SegmentMembershipChange

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/data-types/segmentmembershipchange)

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|Change|[SegmentMembershipChangeType](segmentmembershipchangetype.md)|Type of the segment membership status change.|
|EventId|String|ID of the PlayStream event that caused the segment membership status to change.|
|SegmentId|String|ID of the segment in which the player's membership status changed.|
