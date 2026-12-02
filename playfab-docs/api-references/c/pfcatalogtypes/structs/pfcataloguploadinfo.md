---
author: jasonsandlin
title: "PFCatalogUploadInfo"
description: "PFCatalogUploadInfo data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFCatalogUploadInfo  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfcatalogtypes/structs/pfcataloguploadinfo)

PFCatalogUploadInfo data model.  

## Syntax  
  
```cpp
typedef struct PFCatalogUploadInfo {  
    const char* fileName;  
} PFCatalogUploadInfo;  
```
  
### Members  
  
**`fileName`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Name of the file to be uploaded.
  
  
## Requirements  
  
**Header:** PFCatalogTypes.h
  
## See also  
[PFCatalogTypes members](../pfcatalogtypes_members.md)  

  
  
