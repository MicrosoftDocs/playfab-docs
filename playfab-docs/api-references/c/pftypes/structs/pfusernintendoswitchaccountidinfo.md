---
author: jasonsandlin
title: "PFUserNintendoSwitchAccountIdInfo"
description: "PFUserNintendoSwitchAccountIdInfo data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFUserNintendoSwitchAccountIdInfo  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pftypes/structs/pfusernintendoswitchaccountidinfo)

PFUserNintendoSwitchAccountIdInfo data model.  

## Syntax  
  
```cpp
typedef struct PFUserNintendoSwitchAccountIdInfo {  
    const char* nintendoSwitchAccountSubjectId;  
} PFUserNintendoSwitchAccountIdInfo;  
```
  
### Members  
  
**`nintendoSwitchAccountSubjectId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Nintendo Switch account subject ID.
  
  
## Requirements  
  
**Header:** PFTypes.h
  
## See also  
[PFTypes members](../pftypes_members.md)  

  
  
