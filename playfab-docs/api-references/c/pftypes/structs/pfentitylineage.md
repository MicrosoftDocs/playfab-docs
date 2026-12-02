---
author: jasonsandlin
title: "PFEntityLineage"
description: "PFEntityLineage data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFEntityLineage  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pftypes/structs/pfentitylineage)

PFEntityLineage data model.  

## Syntax  
  
```cpp
typedef struct PFEntityLineage {  
    const char* characterId;  
    const char* groupId;  
    const char* masterPlayerAccountId;  
    const char* namespaceId;  
    const char* titleId;  
    const char* titlePlayerAccountId;  
} PFEntityLineage;  
```
  
### Members  
  
**`characterId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The Character Id of the associated entity.
  
**`groupId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The Group Id of the associated entity.
  
**`masterPlayerAccountId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The Master Player Account Id of the associated entity.
  
**`namespaceId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The Namespace Id of the associated entity.
  
**`titleId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The Title Id of the associated entity.
  
**`titlePlayerAccountId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The Title Player Account Id of the associated entity.
  
  
## Requirements  
  
**Header:** PFTypes.h
  
## See also  
[PFTypes members](../pftypes_members.md)  

  
  
