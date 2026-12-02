---
author: jasonsandlin
title: "PFCatalogCatalogSpecificConfig"
description: "PFCatalogCatalogSpecificConfig data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFCatalogCatalogSpecificConfig  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfcatalogtypes/structs/pfcatalogcatalogspecificconfig)

PFCatalogCatalogSpecificConfig data model.  

## Syntax  
  
```cpp
typedef struct PFCatalogCatalogSpecificConfig {  
    const char* const* contentTypes;  
    uint32_t contentTypesCount;  
    const char* const* tags;  
    uint32_t tagsCount;  
} PFCatalogCatalogSpecificConfig;  
```
  
### Members  
  
**`contentTypes`** &nbsp; const char* const*  
*may be nullptr*  
  
(Optional) The set of content types that will be used for validation. Each content type can have a maximum character length of 40 and up to 128 types can be listed.
  
**`contentTypesCount`** &nbsp; uint32_t  
  
Count of contentTypes
  
**`tags`** &nbsp; const char* const*  
*may be nullptr*  
  
(Optional) The set of tags that will be used for validation. Each tag can have a maximum character length of 32 and up to 1024 tags can be listed.
  
**`tagsCount`** &nbsp; uint32_t  
  
Count of tags
  
  
## Requirements  
  
**Header:** PFCatalogTypes.h
  
## See also  
[PFCatalogTypes members](../pfcatalogtypes_members.md)  

  
  
