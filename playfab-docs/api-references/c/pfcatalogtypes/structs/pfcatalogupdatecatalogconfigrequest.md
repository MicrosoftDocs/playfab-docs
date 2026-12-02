---
author: jasonsandlin
title: "PFCatalogUpdateCatalogConfigRequest"
description: "PFCatalogUpdateCatalogConfigRequest data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFCatalogUpdateCatalogConfigRequest  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfcatalogtypes/structs/pfcatalogupdatecatalogconfigrequest)

PFCatalogUpdateCatalogConfigRequest data model.  

## Syntax  
  
```cpp
typedef struct PFCatalogUpdateCatalogConfigRequest {  
    PFCatalogCatalogConfig const* config;  
    PFStringDictionaryEntry const* customTags;  
    uint32_t customTagsCount;  
} PFCatalogUpdateCatalogConfigRequest;  
```
  
### Members  
  
**`config`** &nbsp; [PFCatalogCatalogConfig](pfcatalogcatalogconfig.md) const*  
*may be nullptr*  
  
(Optional) The updated catalog configuration.
  
**`customTags`** &nbsp; [PFStringDictionaryEntry](../../pftypes/structs/pfstringdictionaryentry.md) const*  
*may be nullptr*  
  
(Optional) The optional custom tags associated with the request (e.g. build number, external trace identifiers, etc.).
  
**`customTagsCount`** &nbsp; uint32_t  
  
Count of customTags
  
  
## Requirements  
  
**Header:** PFCatalogTypes.h
  
## See also  
[PFCatalogTypes members](../pfcatalogtypes_members.md)  

  
  
