---
author: jasonsandlin
title: "PFMultiplayerServerBuildAliasParams"
description: "PFMultiplayerServerBuildAliasParams data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: "11/13/2026"
---

# PFMultiplayerServerBuildAliasParams  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfmultiplayerservertypes/structs/pfmultiplayerserverbuildaliasparams)

PFMultiplayerServerBuildAliasParams data model.  

## Syntax  
  
```cpp
typedef struct PFMultiplayerServerBuildAliasParams {  
    const char* aliasId;  
} PFMultiplayerServerBuildAliasParams;  
```
  
### Members  
  
**`aliasId`** &nbsp; const char*  
*is null-terminated*  
  
The GUID string alias ID to use for the request.
  
  
## Requirements  
  
**Header:** PFMultiplayerServerTypes.h
  
## See also  
[PFMultiplayerServerTypes members](../pfmultiplayerservertypes_members.md)  

  
  
