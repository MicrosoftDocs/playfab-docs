---
title: Telemetry Keys QuickStart
author: sofiamarinv
description: How to create Telemetry Keys in Game Manager
ms.author: sofiamarin
ms.date: 10/13/2023
ms.topic: article
ms.service: azure-playfab
keywords: playfab, simplified authentication telemetry, telemetry keys, quickstart
ms.localizationpriority: medium
---

# Telemetry Keys quickstart

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/data-analytics/ingest-data/telemetry-keys-qs)

## Creating Telemetry Keys in Game Manager

- Sign in to [Game Manager](https://developer.playfab.com).
- Go to **My Studios and Titles** page and select your game title to display the dashboard.
- Select **Data** from the menu on the left.
- Select the **Telemetry Keys** tab.
- Select **New telemetry key**.
- Fill the **Key** field. 
- Select **Create telemetry key**.

Here's an example of how the newly created Telemetry Key should look like:

![New telemetry key](media/new-telemetry-key.png)

Once the Telemetry Key has been created, you can use it from your game client when calling [WriteTelemetryEvents API](/rest/api/playfab/events/play-stream-events/write-telemetry-events) by including it via HTTP header X-TelemetryKey as called out in the Overview page. You can look at an example here: [Telemetry Keys Overview](telemetry-keys-overview.md) in the Section **Specifying Entities for Events**.