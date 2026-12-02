---
author: vicodex
title: DeliveryOption
description: The type of delivery guarantee for a message.
ms.author: victorku
ms.topic: reference
ms.service: azure-playfab
ms.date: 06/22/2020
---

# DeliveryOption

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/networking/unity-party-api-reference/enums/partyunitydeliveryoption)

The type of delivery guarantee for a message.

## Syntax

```csharp
public enum DeliveryOption
{
    BestEffort,
    Guaranteed
}
```

## Constants

| **Constant** | **Description** |
| --- | --- |
| **BestEffort** | The message is sent without reliability or sequential guarantees. |
| **Guaranteed** | The message is guaranteed to arrive and in the correct order. |
