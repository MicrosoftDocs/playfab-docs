---
author: jasonsandlin
title: "PFCatalogStoreReference"
description: "PFCatalogStoreReference data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFCatalogStoreReference  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfcatalogtypes/structs/pfcatalogstorereference)

PFCatalogStoreReference data model.  

## Syntax  
  
```cpp
typedef struct PFCatalogStoreReference {  
    PFCatalogCatalogAlternateId const* alternateId;  
    const char* id;  
} PFCatalogStoreReference;  
```
  
### Members  
  
**`alternateId`** &nbsp; [PFCatalogCatalogAlternateId](pfcatalogcatalogalternateid.md) const*  
*may be nullptr*  
  
(Optional) An alternate ID of the store.
  
**`id`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The unique ID of the store.
  
  
## Requirements  
  
**Header:** PFCatalogTypes.h
  
## See also  
[PFCatalogTypes members](../pfcatalogtypes_members.md)  

  
  
