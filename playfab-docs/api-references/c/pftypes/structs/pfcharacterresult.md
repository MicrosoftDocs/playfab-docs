---
author: jasonsandlin
title: "PFCharacterResult"
description: "PFCharacterResult data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFCharacterResult  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pftypes/structs/pfcharacterresult)

PFCharacterResult data model.  

## Syntax  
  
```cpp
typedef struct PFCharacterResult {  
    const char* characterId;  
    const char* characterName;  
    const char* characterType;  
} PFCharacterResult;  
```
  
### Members  
  
**`characterId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The id for this character on this player.
  
**`characterName`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The name of this character.
  
**`characterType`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The type-string that was given to this character on creation.
  
  
## Requirements  
  
**Header:** PFTypes.h
  
## See also  
[PFTypes members](../pftypes_members.md)  

  
  
