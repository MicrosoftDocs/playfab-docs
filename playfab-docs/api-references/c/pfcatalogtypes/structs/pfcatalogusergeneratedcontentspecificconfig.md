---
author: jasonsandlin
title: "PFCatalogUserGeneratedContentSpecificConfig"
description: "PFCatalogUserGeneratedContentSpecificConfig data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFCatalogUserGeneratedContentSpecificConfig  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfcatalogtypes/structs/pfcatalogusergeneratedcontentspecificconfig)

PFCatalogUserGeneratedContentSpecificConfig data model.  

## Syntax  
  
```cpp
typedef struct PFCatalogUserGeneratedContentSpecificConfig {  
    const char* const* contentTypes;  
    uint32_t contentTypesCount;  
    const char* const* tags;  
    uint32_t tagsCount;  
} PFCatalogUserGeneratedContentSpecificConfig;  
```
  
### Members  
  
**`contentTypes`** &nbsp; const char* const*  
*may be nullptr*  
  
(Optional) The set of content types that will be used for validation.
  
**`contentTypesCount`** &nbsp; uint32_t  
  
Count of contentTypes
  
**`tags`** &nbsp; const char* const*  
*may be nullptr*  
  
(Optional) The set of tags that will be used for validation.
  
**`tagsCount`** &nbsp; uint32_t  
  
Count of tags
  
  
## Requirements  
  
**Header:** PFCatalogTypes.h
  
## See also  
[PFCatalogTypes members](../pfcatalogtypes_members.md)  

  
  
