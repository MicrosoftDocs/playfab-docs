---
author: jasonsandlin
title: "PFStatisticsStatisticColumn"
description: "PFStatisticsStatisticColumn data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 08/20/2026
---

# PFStatisticsStatisticColumn  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfstatisticstypes/structs/pfstatisticsstatisticcolumn)

PFStatisticsStatisticColumn data model.  

## Syntax  
  
```cpp
typedef struct PFStatisticsStatisticColumn {  
    PFStatisticsStatisticAggregationMethod aggregationMethod;  
    const char* name;  
} PFStatisticsStatisticColumn;  
```
  
### Members  
  
**`aggregationMethod`** &nbsp; [PFStatisticsStatisticAggregationMethod](../enums/pfstatisticsstatisticaggregationmethod.md)  
  
Aggregation method for calculating new value of a statistic.
  
**`name`** &nbsp; const char*  
*is null-terminated*  
  
Name of the statistic column, as originally configured.
  
  
## Requirements  
  
**Header:** PFStatisticsTypes.h
  
## See also  
[PFStatisticsTypes members](../pfstatisticstypes_members.md)  

  
  
