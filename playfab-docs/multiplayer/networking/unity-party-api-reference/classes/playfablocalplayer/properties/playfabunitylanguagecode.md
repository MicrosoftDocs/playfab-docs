---
author: vicodex
title: PlayFabLocalPlayer.LanguageCode
description: Gets or sets the language code for the player.
ms.author: victorku
ms.topic: reference
ms.service: azure-playfab
ms.date: 06/22/2020
---

# LanguageCode

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/networking/unity-party-api-reference/classes/playfablocalplayer/properties/playfabunitylanguagecode)

Gets or sets the language code for the player.

Currently, setting the language will only have effect before creating or joining a Party network.

```csharp
public string PlayFabLocalPlayer.LanguageCode { get; set; }
```

## Property Value

LanguageCode

[string](/dotnet/api/system.string?view=netcore-3.1&preserve-view=true)

The BCP 47 language code associated with the player.
