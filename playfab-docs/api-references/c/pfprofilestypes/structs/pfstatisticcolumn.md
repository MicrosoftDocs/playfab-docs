---
author: jasonsandlin
title: "PFStatisticColumn"
description: "PFStatisticColumn data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFStatisticColumn  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfprofilestypes/structs/pfstatisticcolumn)

PFStatisticColumn data model.  

## Syntax  
  
```cpp
typedef struct PFStatisticColumn {  
    PFStatisticAggregationMethod aggregationMethod;  
    const char* name;  
} PFStatisticColumn;  
```
  
### Members  
  
**`aggregationMethod`** &nbsp; [PFStatisticAggregationMethod](../enums/pfstatisticaggregationmethod.md)  
  
Aggregation method for calculating new value of a statistic.
  
**`name`** &nbsp; const char*  
*is null-terminated*  
  
Name of the statistic column, as originally configured.
  
  
## Requirements  
  
**Header:** PFProfilesTypes.h
  
## See also  
[PFProfilesTypes members](../pfprofilestypes_members.md)  

  
  
