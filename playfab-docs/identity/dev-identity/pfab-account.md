---
title: Creating a PlayFab Account
author: antnguyen89
description: Describes how to create a PlayFab account.
ms.author: antnguyen
ms.date: 02/20/2025
ms.topic: article
ms.service: azure-playfab
keywords: playfab, developer account, game manager, sdk, api
ms.localizationpriority: medium
---

# Creating a PlayFab account

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/identity/dev-identity/pfab-account)

Before you can call any PlayFab API, you must have a [PlayFab developer account](https://developer.playfab.com). If you already have a PlayFab account, you can skip this step.

![PlayFab - Create your account](media/playfab-create-new-account.png)

Once you have a PlayFab account, navigate to the PlayFab home page, [https://developer.playfab.com](https://developer.playfab.com), and sign in.

Since PlayFab doesn't know the name of your game studio or the title of your game, when you create a studio, a placeholder title called **My Game** is created for you. You can edit your title's information in the **Create Title** screen at any time.

> [!NOTE]
> The **Title ID** is unique to your game, which we refer to as a title. You will use this value when you make PlayFab API calls (your **Title ID** will *not* be **BCFE**).

![PlayFab - Create a new game](media/playfab-create-new-game.png)

PlayFab created your first title is automatically. To create another new title, select **New title** from the Ellipsis menu.

## Open the Game Manager for your title

Before installing any SDK, select a game title to enter Game Manager. Take the time to familiarize yourself with the various sections in the Game Manager dashboard.

For a more detailed overview, visit the [Game Manager quickstart](../../live-service-management/gamemanager/quickstart.md).

The PlayFab Game Manager allows you to do whatever you need to with your game title. Once you have a grasp on the aspects of the Game Manager, install the SDK so you can start using APIs. for more information on how to do install the SDK, see [SDKs overview](../../sdks/sdk-overview.md).
