---
title: title_profile_view_constraints_changed
author: joannaleecy
description: title_profile_view_constraints_changed event.
ms.author: jenelleb
ms.date: 02/19/2019
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# title_profile_view_constraints_changed

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/PlayerIdentity/title-profile-view-constraints-changed)

This event is triggered when a profile view constraint is changed for the title.

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|DeveloperId|String||
|PreviousProfileViewConstraints|String|Profile view constraints before the change as a JSON string.|
|ProfileType|String|The profile type of the profile view constraints.|
|ProfileViewConstraints|String|Profile view constraints after the change as a JSON string.|
|UserId|String||

## Common Properties

[!INCLUDE [common-properties](../../../includes/_common-properties-eventsv1.md)]
