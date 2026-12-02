---
author: vicodex
title: AccessibilityMode
description: Options that specify which accessibility settings are enabled.
ms.author: victorku
ms.topic: reference
ms.service: azure-playfab
ms.date: 06/22/2020
---

# AccessibilityMode

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/networking/unity-party-api-reference/enums/partyunityaccessibilitymode)

Options that specify which accessibility settings are enabled.

## Syntax

```csharp
public enum AccessibilityMode
{
    None,
    PlatformDefault,
    Enabled
}
```

## Constants

| **Constant** | **Description** |
| --- | --- |
| **None** | No accessibility settings are enabled. |
| **PlatformDefault** | The accessibility settings are enabled based on the user and/or platform's settings. |
| **Enabled** | The accessibility settings are always enabled. |