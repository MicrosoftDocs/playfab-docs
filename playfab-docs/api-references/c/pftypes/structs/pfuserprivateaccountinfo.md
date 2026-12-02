---
author: jasonsandlin
title: "PFUserPrivateAccountInfo"
description: "PFUserPrivateAccountInfo data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFUserPrivateAccountInfo  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pftypes/structs/pfuserprivateaccountinfo)

PFUserPrivateAccountInfo data model.  

## Syntax  
  
```cpp
typedef struct PFUserPrivateAccountInfo {  
    const char* email;  
} PFUserPrivateAccountInfo;  
```
  
### Members  
  
**`email`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) User email address.
  
  
## Requirements  
  
**Header:** PFTypes.h
  
## See also  
[PFTypes members](../pftypes_members.md)  

  
  
