---
author: jasonsandlin
title: "PFCatalogModerationState"
description: "PFCatalogModerationState data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFCatalogModerationState  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfcatalogtypes/structs/pfcatalogmoderationstate)

PFCatalogModerationState data model.  

## Syntax  
  
```cpp
typedef struct PFCatalogModerationState {  
    time_t const* lastModifiedDate;  
    const char* reason;  
    PFCatalogModerationStatus const* status;  
} PFCatalogModerationState;  
```
  
### Members  
  
**`lastModifiedDate`** &nbsp; time_t const*  
*may be nullptr*  
  
(Optional) The date and time this moderation state was last updated.
  
**`reason`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The current stated reason for the associated item being moderated.
  
**`status`** &nbsp; [PFCatalogModerationStatus](../enums/pfcatalogmoderationstatus.md) const*  
*may be nullptr*  
  
(Optional) The current moderation status for the associated item.
  
  
## Requirements  
  
**Header:** PFCatalogTypes.h
  
## See also  
[PFCatalogTypes members](../pfcatalogtypes_members.md)  

  
  
