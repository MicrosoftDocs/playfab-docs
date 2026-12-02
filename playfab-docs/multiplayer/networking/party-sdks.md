---
title: PlayFab Party SDKs
author: joannaleecy
description: Learn about the SDKs for PlayFab Party.
ms.author: jenelleb
ms.date: 02/22/2021
ms.topic: article
ms.service: azure-playfab
keywords: playfab, multiplayer, networking, party, sdk, sample
ms.localizationpriority: medium
---

# PlayFab Party SDKs

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/networking/party-sdks/overview)

This topic describes all the PlayFab Party SDKs that are currently available.

If you don't find what you need, let us know by writing a post on our [forums](https://community.playfab.com/index.html).

Access to SDKs for Nintendo Switch, Nintendo Switch 2, PlayStation&#174;4, PlayStation&#174;5, and Xbox (GDK) requires special approval and adherence to platform policies. For more information, see [Request access for SDKs and samples](../../sdks/request-access-for-sdks-samples.md).

If you're looking for the core PlayFab SDK that helps you implement a majority of our features, including LiveOps, economy, and data analytics, see [PlayFab SDKs](../../sdks/playfab-sdk-intro.md).

"PlayStation" is a registered trademark or trademark of Sony Interactive Entertainment Inc.

> [!TIP]
> Unsure if this is the SDK you need? See [SDK overview - PlayFab SDK, Party SDK, Multiplayer Server SDK](../../sdks/sdk-overview.md).

## By content type

| SDK/library| Platform/operating system|
|------------|--------------------------|
| C/C++ SDK    |[Android, iOS, Linux, macOS](https://github.com/PlayFab/PlayFabParty/releases),[Windows 10, Windows 8.1](https://www.nuget.org/packages/Microsoft.PlayFab.PlayFabParty.Cpp.Windows), [Switch](https://dev.azure.com/PlayFabPrivate/Switch/_git/PlayFabPartySwitch), [Switch 2](https://dev.azure.com/PlayFabPrivate/Switch2/_git/PlayFabPartySwitch2), [PlayStation 4](https://dev.azure.com/PlayFabPrivate/PS4/_git/PlayFabPartyPS4), [PlayStation 5](https://dev.azure.com/PlayFabPrivate/PS5/_git/PlayFabPartyPS5), [PC (GDK)](https://aka.ms/gdk), and [Xbox (GDK)](https://aka.ms/gdkdl) (Use the version that's included in the GDK.)|
| Unity SDK  |[Android, iOS, Windows 10, Windows 8.1, PC (GDK), and Xbox (GDK)](https://github.com/PlayFab/PlayFabPartyUnity/releases), [PlayStation 4](https://dev.azure.com/PlayFabPrivate/PS4/_git/PlayFabPartyUnityPS4), [PlayStation 5](https://dev.azure.com/PlayFabPrivate/PS5/_git/PlayFabPartyUnityPS5), [Switch](https://dev.azure.com/PlayFabPrivate/Switch/_git/PlayFabPartyUnitySwitch)|
| Unity Editor Extensions | [Unity game engine](https://github.com/PlayFab/UnityEditorExtensions/releases)|
| Unreal SDK |[PC (GDK), Xbox (GDK), Windows 10, Steam, Switch, PlayStation 4, and PlayStation 5](https://github.com/PlayFab/PlayFabMultiplayerUnreal)|
| Xbox Live Helper Library|[Windows 10, Windows 8.1](https://www.nuget.org/packages/Microsoft.PlayFab.PlayFabPartyXboxLive.Cpp.Windows), [PC (GDK)](https://aka.ms/gdk), and [Xbox (GDK)](https://aka.ms/gdkdl) (Use the version that's included in the GDK.)|

## By platform/operating system

| Platform/operating system| SDK/library|
|--------------------------|------------|
| Android | [C/C++](https://github.com/PlayFab/PlayFabParty/releases), [C/C++ NuGet package](https://www.nuget.org/packages/Microsoft.PlayFab.PlayFabParty.Cpp.Windows/), [Unity](https://github.com/PlayFab/PlayFabPartyUnity/releases)|
| iOS | [C/C++](https://github.com/PlayFab/PlayFabParty/releases), [Unity](https://github.com/PlayFab/PlayFabPartyUnity/releases)|
| Switch | [C/C++](https://dev.azure.com/PlayFabPrivate/Switch/_git/PlayFabPartySwitch), [Unity](https://dev.azure.com/PlayFabPrivate/Switch/_git/PlayFabPartyUnitySwitch), [Unreal](https://github.com/PlayFab/PlayFabMultiplayerUnreal), [C/C++ and Unity NuGet packages](https://dev.azure.com/PlayFabPrivate/Switch/_artifacts/feed/SwitchGeneral) |
| Switch 2 | [C/C++](https://dev.azure.com/PlayFabPrivate/Switch2/_git/PlayFabPartySwitch2), [C/C++ NuGet package](https://dev.azure.com/PlayFabPrivate/Switch2/_artifacts/feed/Switch2General) |
| PlayStation 4| [C/C++](https://dev.azure.com/PlayFabPrivate/PS4/_git/PlayFabPartyPS4), [Unity](https://dev.azure.com/PlayFabPrivate/PS4/_git/PlayFabPartyUnityPS4), [Unreal](https://github.com/PlayFab/PlayFabMultiplayerUnreal), [C/C++ and Unity NuGet packages](https://dev.azure.com/PlayFabPrivate/PS4/_artifacts/feed/PS4General) |
| PlayStation 5 | [C/C++](https://dev.azure.com/PlayFabPrivate/PS5/_git/PlayFabPartyPS5), [Unity](https://dev.azure.com/PlayFabPrivate/PS5/_git/PlayFabPartyUnityPS5), [Unreal](https://github.com/PlayFab/PlayFabMultiplayerUnreal), [C/C++ and Unity NuGet packages](https://dev.azure.com/PlayFabPrivate/PS5/_artifacts/feed/PS5General)|
| Xbox (GDK) | [C/C++ SDK, Xbox Live Helper Library](https://aka.ms/gdkdl) (Use the version that's included in the GDK.), [Unity](https://github.com/PlayFab/PlayFabPartyUnity/releases), [Unreal](https://aka.ms/gdkdl) (under **Add-ins**)|
| PC (GDK) | [C/C++ SDK, Xbox Live Helper Library](https://aka.ms/gdk), [Unity](https://github.com/PlayFab/PlayFabPartyUnity/releases), [Unreal](https://aka.ms/gdkdl) (under **Add-ins**) |
| Windows 10, Windows 8.1 |[C/C++](https://www.nuget.org/packages/Microsoft.PlayFab.PlayFabParty.Cpp.Windows/), [Xbox Live Helper Library](https://www.nuget.org/packages/Microsoft.PlayFab.PlayFabPartyXboxLive.Cpp.Windows)|
| Linux | [C/C++](https://github.com/PlayFab/PlayFabParty/releases)|
| macOS | [C/C++](https://github.com/PlayFab/PlayFabParty/releases)|


## See also

* [Party samples](party-samples.md)
* [Quickstart for Android](android-specific-requirements.md)
* [Quickstart for iOS and macOS](apple-specific-requirements.md)
* [Quickstart for Linux](linux-specific-requirements.md)
* [Quickstart for Unity](party-unity-plugin-quickstart.md)
* [Quickstart for Unreal](party-unreal-engine-oss-quickstart.md)
* [Party overview](index.md)
* [Party Quickstart](quickstart.md)

"PlayStation" is a registered trademark or trademark of Sony Interactive Entertainment Inc.
"PS4" is a registered trademark or trademark of Sony Interactive Entertainment Inc.
"PS5" is a registered trademark or trademark of Sony Interactive Entertainment Inc.
