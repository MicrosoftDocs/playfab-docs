---
author: jasonsandlin
title: "PFCatalogKeywordSet"
description: "PFCatalogKeywordSet data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFCatalogKeywordSet  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfcatalogtypes/structs/pfcatalogkeywordset)

PFCatalogKeywordSet data model.  

## Syntax  
  
```cpp
typedef struct PFCatalogKeywordSet {  
    const char* const* values;  
    uint32_t valuesCount;  
} PFCatalogKeywordSet;  
```
  
### Members  
  
**`values`** &nbsp; const char* const*  
*may be nullptr*  
  
(Optional) A list of localized keywords.
  
**`valuesCount`** &nbsp; uint32_t  
  
Count of values
  
  
## Requirements  
  
**Header:** PFCatalogTypes.h
  
## See also  
[PFCatalogTypes members](../pfcatalogtypes_members.md)  

  
  
