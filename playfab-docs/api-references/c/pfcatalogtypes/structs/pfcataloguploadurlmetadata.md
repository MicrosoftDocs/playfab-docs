---
author: jasonsandlin
title: "PFCatalogUploadUrlMetadata"
description: "PFCatalogUploadUrlMetadata data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFCatalogUploadUrlMetadata  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfcatalogtypes/structs/pfcataloguploadurlmetadata)

PFCatalogUploadUrlMetadata data model.  

## Syntax  
  
```cpp
typedef struct PFCatalogUploadUrlMetadata {  
    const char* fileName;  
    const char* id;  
    const char* url;  
} PFCatalogUploadUrlMetadata;  
```
  
### Members  
  
**`fileName`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Name of the file for which this upload URL was requested.
  
**`id`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Unique ID for the binary content to be uploaded to the target URL.
  
**`url`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) URL for the binary content to be uploaded to.
  
  
## Requirements  
  
**Header:** PFCatalogTypes.h
  
## See also  
[PFCatalogTypes members](../pfcatalogtypes_members.md)  

  
  
