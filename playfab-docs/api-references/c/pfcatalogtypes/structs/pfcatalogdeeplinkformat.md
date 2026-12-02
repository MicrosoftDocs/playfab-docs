---
author: jasonsandlin
title: "PFCatalogDeepLinkFormat"
description: "PFCatalogDeepLinkFormat data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFCatalogDeepLinkFormat  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfcatalogtypes/structs/pfcatalogdeeplinkformat)

PFCatalogDeepLinkFormat data model.  

## Syntax  
  
```cpp
typedef struct PFCatalogDeepLinkFormat {  
    const char* format;  
    const char* platform;  
} PFCatalogDeepLinkFormat;  
```
  
### Members  
  
**`format`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The format of the deep link to return. The format should contain '{id}' to represent where the item ID should be placed.
  
**`platform`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The target platform for the deep link.
  
  
## Requirements  
  
**Header:** PFCatalogTypes.h
  
## See also  
[PFCatalogTypes members](../pfcatalogtypes_members.md)  

  
  
