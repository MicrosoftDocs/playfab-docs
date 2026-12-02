---
author: jasonsandlin
title: "PFCatalogGetCatalogConfigResponse"
description: "PFCatalogGetCatalogConfigResponse data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFCatalogGetCatalogConfigResponse  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfcatalogtypes/structs/pfcataloggetcatalogconfigresponse)

PFCatalogGetCatalogConfigResponse data model.  

## Syntax  
  
```cpp
typedef struct PFCatalogGetCatalogConfigResponse {  
    PFCatalogCatalogConfig const* config;  
} PFCatalogGetCatalogConfigResponse;  
```
  
### Members  
  
**`config`** &nbsp; [PFCatalogCatalogConfig](pfcatalogcatalogconfig.md) const*  
*may be nullptr*  
  
(Optional) The catalog configuration.
  
  
## Requirements  
  
**Header:** PFCatalogTypes.h
  
## See also  
[PFCatalogTypes members](../pfcatalogtypes_members.md)  

  
  
