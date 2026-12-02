---
author: jasonsandlin
title: "PFStatisticValue"
description: "PFStatisticValue data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFStatisticValue  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pftypes/structs/pfstatisticvalue)

PFStatisticValue data model.  

## Syntax  
  
```cpp
typedef struct PFStatisticValue {  
    const char* statisticName;  
    int32_t value;  
    uint32_t version;  
} PFStatisticValue;  
```
  
### Members  
  
**`statisticName`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Unique name of the statistic.
  
**`value`** &nbsp; int32_t  
  
Statistic value for the player.
  
**`version`** &nbsp; uint32_t  
  
For updates to an existing statistic value for a player, the version of the statistic when it was loaded.
  
  
## Requirements  
  
**Header:** PFTypes.h
  
## See also  
[PFTypes members](../pftypes_members.md)  

  
  
