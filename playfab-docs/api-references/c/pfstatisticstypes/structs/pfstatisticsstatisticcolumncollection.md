---
author: jasonsandlin
title: "PFStatisticsStatisticColumnCollection"
description: "PFStatisticsStatisticColumnCollection data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 08/20/2026
---

# PFStatisticsStatisticColumnCollection  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfstatisticstypes/structs/pfstatisticsstatisticcolumncollection)

PFStatisticsStatisticColumnCollection data model.  

## Syntax  
  
```cpp
typedef struct PFStatisticsStatisticColumnCollection {  
    PFStatisticsStatisticColumn const* columns;  
    uint32_t columnsCount;  
} PFStatisticsStatisticColumnCollection;  
```
  
### Members  
  
**`columns`** &nbsp; [PFStatisticsStatisticColumn](pfstatisticsstatisticcolumn.md) const*  
*may be nullptr*  
  
(Optional) Columns for the statistic defining the aggregation method for each column.
  
**`columnsCount`** &nbsp; uint32_t  
  
Count of columns
  
  
## Requirements  
  
**Header:** PFStatisticsTypes.h
  
## See also  
[PFStatisticsTypes members](../pfstatisticstypes_members.md)  

  
  
