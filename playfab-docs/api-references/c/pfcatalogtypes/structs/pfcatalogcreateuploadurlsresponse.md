---
author: jasonsandlin
title: "PFCatalogCreateUploadUrlsResponse"
description: "PFCatalogCreateUploadUrlsResponse data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFCatalogCreateUploadUrlsResponse  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfcatalogtypes/structs/pfcatalogcreateuploadurlsresponse)

PFCatalogCreateUploadUrlsResponse data model.  

## Syntax  
  
```cpp
typedef struct PFCatalogCreateUploadUrlsResponse {  
    PFCatalogUploadUrlMetadata const* uploadUrls;  
    uint32_t uploadUrlsCount;  
} PFCatalogCreateUploadUrlsResponse;  
```
  
### Members  
  
**`uploadUrls`** &nbsp; [PFCatalogUploadUrlMetadata](pfcataloguploadurlmetadata.md) const*  
*may be nullptr*  
  
(Optional) List of URLs metadata for the files to be uploaded by the client.
  
**`uploadUrlsCount`** &nbsp; uint32_t  
  
Count of uploadUrls
  
  
## Requirements  
  
**Header:** PFCatalogTypes.h
  
## See also  
[PFCatalogTypes members](../pfcatalogtypes_members.md)  

  
  
