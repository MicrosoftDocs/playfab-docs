---
author: jasonsandlin
title: "PFCatalogFilterOptions"
description: "PFCatalogFilterOptions data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFCatalogFilterOptions  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfcatalogtypes/structs/pfcatalogfilteroptions)

PFCatalogFilterOptions data model.  

## Syntax  
  
```cpp
typedef struct PFCatalogFilterOptions {  
    const char* filter;  
    bool const* includeAllItems;  
} PFCatalogFilterOptions;  
```
  
### Members  
  
**`filter`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The OData filter utilized. Mutually exclusive with 'IncludeAllItems'. More info about Filter Complexity limits can be found here: https://learn.microsoft.com/gaming/playfab/features/economy-v2/catalog/search#limits.
  
**`includeAllItems`** &nbsp; bool const*  
*may be nullptr*  
  
(Optional) The flag that overrides the filter and allows for returning all catalog items. Mutually exclusive with 'Filter'.
  
  
## Requirements  
  
**Header:** PFCatalogTypes.h
  
## See also  
[PFCatalogTypes members](../pfcatalogtypes_members.md)  

  
  
