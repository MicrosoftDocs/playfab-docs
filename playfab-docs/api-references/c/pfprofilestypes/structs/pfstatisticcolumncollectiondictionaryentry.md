---
author: jasonsandlin
title: "PFStatisticColumnCollectionDictionaryEntry"
description: "Dictionary entry for an associative array with PFProfilesStatisticColumnCollection values."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFStatisticColumnCollectionDictionaryEntry  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfprofilestypes/structs/pfstatisticcolumncollectiondictionaryentry)

Dictionary entry for an associative array with PFProfilesStatisticColumnCollection values.  

## Syntax  
  
```cpp
typedef struct PFStatisticColumnCollectionDictionaryEntry {  
    const char* key;  
    PFStatisticColumnCollection const* value;  
} PFStatisticColumnCollectionDictionaryEntry;  
```
  
### Members  
  
**`key`** &nbsp; const char*  
*is null-terminated*  
  
TBD  
  
**`value`** &nbsp; [PFStatisticColumnCollection](pfstatisticcolumncollection.md) const*  
  
TBD  
  
  
## Requirements  
  
**Header:** PFProfilesTypes.h
  
## See also  
[PFProfilesTypes members](../pfprofilestypes_members.md)  

  
  
