---
author: jasonsandlin
title: "PFStatisticsStatisticColumnCollectionDictionaryEntry"
description: "Dictionary entry for an associative array with PFStatisticsStatisticColumnCollection values."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 08/20/2026
---

# PFStatisticsStatisticColumnCollectionDictionaryEntry  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfstatisticstypes/structs/pfstatisticsstatisticcolumncollectiondictionaryentry)

Dictionary entry for an associative array with PFStatisticsStatisticColumnCollection values.  

## Syntax  
  
```cpp
typedef struct PFStatisticsStatisticColumnCollectionDictionaryEntry {  
    const char* key;  
    PFStatisticsStatisticColumnCollection const* value;  
} PFStatisticsStatisticColumnCollectionDictionaryEntry;  
```
  
### Members  
  
**`key`** &nbsp; const char*  
*is null-terminated*  
  
TBD  
  
**`value`** &nbsp; [PFStatisticsStatisticColumnCollection](pfstatisticsstatisticcolumncollection.md) const*  
  
TBD  
  
  
## Requirements  
  
**Header:** PFStatisticsTypes.h
  
## See also  
[PFStatisticsTypes members](../pfstatisticstypes_members.md)  

  
  
