---
author: jasonsandlin
title: "Services C API overview - PFCore.h"
description: "Functions in PFCore.h that initialize and clean up Microsoft PlayFab Core global state."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/13/2026
---

# Services C API overview - PFCore.h

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfcore/pfcore_members)
  
## Functions  

| Function | Description |  
| --- | --- |  
| [PFInitialize](functions/pfinitialize.md) | Initializes PlayFab Core global state on Windows PC, XBOX consoles, Linux, iOS, and macOS. |  
| [PFInitialize (Android)](functions/pfinitialize_2.md) | Android only. Initializes PlayFab Core global state with the Java VM and application context. |  
| [PFUninitializeAsync](functions/pfuninitializeasync.md) | Cleans up PlayFab Core global state asynchronously. |  
