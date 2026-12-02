---
author: jasonsandlin
title: "PFUserFacebookInfo"
description: "PFUserFacebookInfo data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFUserFacebookInfo  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pftypes/structs/pfuserfacebookinfo)

PFUserFacebookInfo data model.  

## Syntax  
  
```cpp
typedef struct PFUserFacebookInfo {  
    const char* facebookId;  
    const char* fullName;  
} PFUserFacebookInfo;  
```
  
### Members  
  
**`facebookId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Facebook identifier.
  
**`fullName`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Facebook full name.
  
  
## Requirements  
  
**Header:** PFTypes.h
  
## See also  
[PFTypes members](../pftypes_members.md)  

  
  
