---
author: jasonsandlin
title: "PFCatalogImage"
description: "PFCatalogImage data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFCatalogImage  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfcatalogtypes/structs/pfcatalogimage)

PFCatalogImage data model.  

## Syntax  
  
```cpp
typedef struct PFCatalogImage {  
    const char* id;  
    const char* tag;  
    const char* type;  
    const char* url;  
} PFCatalogImage;  
```
  
### Members  
  
**`id`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The image unique ID.
  
**`tag`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The client-defined tag associated with this image. Tags must be defined in the Catalog Config before being used in images.
  
**`type`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Images can be defined as either a "thumbnail" or "screenshot". There can only be one "thumbnail" image per item.
  
**`url`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The URL for retrieval of the image.
  
  
## Requirements  
  
**Header:** PFCatalogTypes.h
  
## See also  
[PFCatalogTypes members](../pfcatalogtypes_members.md)  

  
  
