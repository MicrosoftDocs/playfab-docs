---
title: Friends 
author: joannaleecy
description: Landing page for Friends 
ms.author: jenelleb
ms.date: 02/19/2019
ms.topic: article
ms.service: azure-playfab
keywords: playfab, multiplayer, social, friends
ms.localizationpriority: medium
---

# Friends

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/community/associations/friends/index)

Letting players connect with their friends is a great engagement tool for your game! PlayFab offers you the ability to integrate with your players' existing social network (like Facebook, Steam, or Xbox Live) or to manage your own custom friends lists within your game.

Any player in your title may be friends with any other player in your title. Notably, friendship on PlayFab is a one-way street.

If **Julie** adds **Bob** as a friend, there is *no* approval process for **Bob**.  In fact, **Bob** may be unaware.

**Bob** must separately add **Julie** for the friendship to be *mutual*.

If you wish to have reciprocity rules, it is your title's responsibility to enforce these conditions with a custom game server or [CloudScript](../../../live-service-management/service-gateway/automation/cloudscript/index.md) logic, if necessary.
