---
author: jasonsandlin
title: "PFStatisticsEntityStatisticValueDictionaryEntry"
description: "Dictionary entry for an associative array with PFStatisticsEntityStatisticValue values."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 08/20/2026
---

# PFStatisticsEntityStatisticValueDictionaryEntry  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfstatisticstypes/structs/pfstatisticsentitystatisticvaluedictionaryentry)

Dictionary entry for an associative array with PFStatisticsEntityStatisticValue values.  

## Syntax  
  
```cpp
typedef struct PFStatisticsEntityStatisticValueDictionaryEntry {  
    const char* key;  
    PFStatisticsEntityStatisticValue const* value;  
} PFStatisticsEntityStatisticValueDictionaryEntry;  
```
  
### Members  
  
**`key`** &nbsp; const char*  
*is null-terminated*  
  
TBD  
  
**`value`** &nbsp; [PFStatisticsEntityStatisticValue](pfstatisticsentitystatisticvalue.md) const*  
  
TBD  
  
  
## Requirements  
  
**Header:** PFStatisticsTypes.h
  
## See also  
[PFStatisticsTypes members](../pfstatisticstypes_members.md)  

  
  
