---
author: jasonsandlin
title: "PFCatalogGetItemPublishStatusResponse"
description: "PFCatalogGetItemPublishStatusResponse data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFCatalogGetItemPublishStatusResponse  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfcatalogtypes/structs/pfcataloggetitempublishstatusresponse)

PFCatalogGetItemPublishStatusResponse data model.  

## Syntax  
  
```cpp
typedef struct PFCatalogGetItemPublishStatusResponse {  
    PFCatalogPublishResult const* result;  
    const char* statusMessage;  
} PFCatalogGetItemPublishStatusResponse;  
```
  
### Members  
  
**`result`** &nbsp; [PFCatalogPublishResult](../enums/pfcatalogpublishresult.md) const*  
*may be nullptr*  
  
(Optional) High level status of the published item.
  
**`statusMessage`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Descriptive message about the current status of the publish.
  
  
## Requirements  
  
**Header:** PFCatalogTypes.h
  
## See also  
[PFCatalogTypes members](../pfcatalogtypes_members.md)  

  
  
