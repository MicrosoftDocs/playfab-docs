---
author: jasonsandlin
title: "PFUserXboxInfo"
description: "PFUserXboxInfo data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFUserXboxInfo  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pftypes/structs/pfuserxboxinfo)

PFUserXboxInfo data model.  

## Syntax  
  
```cpp
typedef struct PFUserXboxInfo {  
    const char* xboxUserId;  
    const char* xboxUserSandbox;  
} PFUserXboxInfo;  
```
  
### Members  
  
**`xboxUserId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) XBox user ID.
  
**`xboxUserSandbox`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) XBox user sandbox.
  
  
## Requirements  
  
**Header:** PFTypes.h
  
## See also  
[PFTypes members](../pftypes_members.md)  

  
  
