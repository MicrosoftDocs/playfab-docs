---
title: Microsoft Accounts Authentication for PlayFab
author: antnguyen89
description: Provides an introduction to Microsoft Account authentication and steps for how to create a user with this auth method
ms.author: antnguyen
ms.date: 02/20/2025
ms.topic: article
ms.service: azure-playfab
keywords: playfab, analytics, metrics, webhooks, events
ms.localizationpriority: medium
---

# Account Authentication for PlayFab Game Manager

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/identity/dev-identity/authentication/aad-authentication)

> [!NOTE]
> All **New** PlayFab user accounts after July 27th 2024 must use a Microsoft authentication service.

PlayFab supports two methods for user authentication. The first is the original PlayFab user authentication system. The second and recommended is Microsoft's authentication services - Microsoft Account and Microsoft Entra ID (formerly known as Azure Active Directory). 

### Sign-up with a Microsoft Authenticated Account

You can create a new PlayFab account using an existing or new Microsoft Account. The PlayFab authentication system is no longer available for new accounts.

1. Navigate to [PlayFab's Signup page](https://developer.playfab.com).
2. Select **Sign up with Microsoft** and follow the signup flow.

    ![Sign up with Microsoft](media/aad-sign-up.png)

### To create a new Microsoft Authenticated user

1. Navigate to your studio's users section.

    ![Studio Users](media/AADDoc1.png)

2. Select **Add User** in the top right 

3. Add the required details and configurations including selecting **Microsoft** as the authentication provider.

    ![Select Microsoft Authentication](media/aad-new-user.png)

3. Select **Add user** when done to send an invite to the user. The user then registers via a Microsoft Account.

    ![Sign in with Microsoft](media/aad-auth-log-in.png)

### Microsoft Account Limitations

Microsoft Account authentication is functional for individual users, including Microsoft Account token exchange for programmatic authentication. It doesn't support groups or graph.
