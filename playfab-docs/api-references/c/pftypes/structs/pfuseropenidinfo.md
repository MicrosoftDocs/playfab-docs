---
author: jasonsandlin
title: "PFUserOpenIdInfo"
description: "PFUserOpenIdInfo data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFUserOpenIdInfo  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pftypes/structs/pfuseropenidinfo)

PFUserOpenIdInfo data model.  

## Syntax  
  
```cpp
typedef struct PFUserOpenIdInfo {  
    const char* connectionId;  
    const char* issuer;  
    const char* subject;  
} PFUserOpenIdInfo;  
```
  
### Members  
  
**`connectionId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) OpenID Connection ID.
  
**`issuer`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) OpenID Issuer.
  
**`subject`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) OpenID Subject.
  
  
## Requirements  
  
**Header:** PFTypes.h
  
## See also  
[PFTypes members](../pftypes_members.md)  

  
  
