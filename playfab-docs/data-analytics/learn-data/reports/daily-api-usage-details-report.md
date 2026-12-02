---
title: Daily API Usage Details Report
author: joannaleecy
description: Describes the report that tracks the PlayFab API calls used by your title.
ms.author: jenelleb
ms.date: 10/30/2018
ms.topic: article
ms.service: azure-playfab
keywords: playfab, analytics, reports
ms.localizationpriority: medium
---

# Daily API Usage Details report

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/data-analytics/learn-data/reports/daily-api-usage-details-report)

The daily API Usage Details report contains statistics for each API call, aggregated by the API name on an hourly basis. The table contains the following metrics:

- **Total API Calls**, **Total Errors** and **Total Successful** - These columns allow you to check the overall usage and stability of your API calls.
- **Average Response Time**, **Total Response Time**, **Average Received bytes**, **Total Received bytes**, **Average Sent bytes**, and **Total Sent** (**MB**) - These columns are useful for monitoring system performance, as well as optimizing some user-defined, heavy-duty function calls (for example, CloudScript).

![Daily API usage details report table](media/tutorials/daily-api-usage-details-report-table.png)

If you experience lag spikes in your application while executing API calls, you can refer to this report to track down the underlying cause.

For example - using the report, you will be able to check whether the data was too large, or that a handler worked inefficiently. You can further utilize the report to tune the performance of CloudScript execution by adjusting its behavior and associated data.

## Populating the report

Any API call will be captured and included into this report. Check the [PlayFab API Reference documentation](../../../api-references/index.md) for the list of all API options.
