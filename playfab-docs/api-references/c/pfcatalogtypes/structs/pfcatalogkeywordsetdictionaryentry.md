---
author: jasonsandlin
title: "PFCatalogKeywordSetDictionaryEntry"
description: "Dictionary entry for an associative array with PFCatalogKeywordSet values."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFCatalogKeywordSetDictionaryEntry  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfcatalogtypes/structs/pfcatalogkeywordsetdictionaryentry)

Dictionary entry for an associative array with PFCatalogKeywordSet values.  

## Syntax  
  
```cpp
typedef struct PFCatalogKeywordSetDictionaryEntry {  
    const char* key;  
    PFCatalogKeywordSet const* value;  
} PFCatalogKeywordSetDictionaryEntry;  
```
  
### Members  
  
**`key`** &nbsp; const char*  
*is null-terminated*  
  
TBD  
  
**`value`** &nbsp; [PFCatalogKeywordSet](pfcatalogkeywordset.md) const*  
  
TBD  
  
  
## Requirements  
  
**Header:** PFCatalogTypes.h
  
## See also  
[PFCatalogTypes members](../pfcatalogtypes_members.md)  

  
  
