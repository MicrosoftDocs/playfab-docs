---
title: Scheduled Scaling
author: joannaleecy
description: Scheduled Scaling for PlayFab insights
ms.author: jenelleb
ms.date: 07/23/2026
ms.topic: article
ms.service: azure-playfab
keywords: playfab, insights
ms.localizationpriority: medium
---

# Insights Scheduled Scaling

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/data-analytics/legacy/insights/scheduled-scaling)

> [!NOTE]
> PlayFab Insights Management was retired on 3/31/2026. We recommend using [Data Connections](../../export-data/data-connection-adx.md) to manage your performance and cost going forward. If your title is still using **Scheduled Scaling**, continue to see this article for best practice details. For more information, see [PlayFab Digest: March feature updates](https://developer.microsoft.com/en-us/games/articles/2026/04/playfab-digest-march-feature-updates/).

The Insights Performance Level can be set to scale up and down at specific times of the day. This allows a studio to match their analytics resources demand to their supply and optimize costs. Scheduled Tasks can be found under automation in Game Manager. It can also be reached by clicking the *Add Insights scaling scheduled task* button in Insights Management. 

![Insights Schedule](media/insights-schedule.png)

To create a task for scaling your cluster:

1. Provide a name and description for the task.
2. Select the type "Insights scheduled scaling".
3. Select the performance level you wish to scale to.  
4. Select "recurring" on the right under "SCHEDULE" and provide a valid cron expression.
5. Select Save at the bottom.

The scheduled scale appears in the scheduled tasks section and in the Insights Management Page. The task can be deactivated without deleting if you don't want it to run, but also don't want to delete it.

## **Recommendation**

Changing your performance level allocates hardware resources to your data system immediately. However, transferring data into your new resources can take several minutes. It isn't recommended that you schedule large changes in performance level quickly after previous changes. See [Best Practices](best-practices.md) for recommendations. 
