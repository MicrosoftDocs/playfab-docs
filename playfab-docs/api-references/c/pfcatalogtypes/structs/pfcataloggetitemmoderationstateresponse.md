---
author: jasonsandlin
title: "PFCatalogGetItemModerationStateResponse"
description: "PFCatalogGetItemModerationStateResponse data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFCatalogGetItemModerationStateResponse  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfcatalogtypes/structs/pfcataloggetitemmoderationstateresponse)

PFCatalogGetItemModerationStateResponse data model.  

## Syntax  
  
```cpp
typedef struct PFCatalogGetItemModerationStateResponse {  
    PFCatalogModerationState const* state;  
} PFCatalogGetItemModerationStateResponse;  
```
  
### Members  
  
**`state`** &nbsp; [PFCatalogModerationState](pfcatalogmoderationstate.md) const*  
*may be nullptr*  
  
(Optional) The current moderation state for the requested item.
  
  
## Requirements  
  
**Header:** PFCatalogTypes.h
  
## See also  
[PFCatalogTypes members](../pfcatalogtypes_members.md)  

  
  
