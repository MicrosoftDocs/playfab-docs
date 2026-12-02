---
author: jasonsandlin
title: "PFUserPsnInfo"
description: "PFUserPsnInfo data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFUserPsnInfo  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pftypes/structs/pfuserpsninfo)

PFUserPsnInfo data model.  

## Syntax  
  
```cpp
typedef struct PFUserPsnInfo {  
    const char* psnAccountId;  
    const char* psnOnlineId;  
    const char* psnSandboxId;  
} PFUserPsnInfo;  
```
  
### Members  
  
**`psnAccountId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) PlayStation :tm: Network account ID.
  
**`psnOnlineId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) PlayStation :tm: Network online ID.
  
**`psnSandboxId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) PlayStation :tm: Network sandbox ID.
  
  
## Requirements  
  
**Header:** PFTypes.h
  
## See also  
[PFTypes members](../pftypes_members.md)  

  
  
