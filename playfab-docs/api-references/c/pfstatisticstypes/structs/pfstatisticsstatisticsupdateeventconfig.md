---
author: jasonsandlin
title: "PFStatisticsStatisticsUpdateEventConfig"
description: "PFStatisticsStatisticsUpdateEventConfig data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 08/20/2026
---

# PFStatisticsStatisticsUpdateEventConfig  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfstatisticstypes/structs/pfstatisticsstatisticsupdateeventconfig)

PFStatisticsStatisticsUpdateEventConfig data model.  

## Syntax  
  
```cpp
typedef struct PFStatisticsStatisticsUpdateEventConfig {  
    PFEventType eventType;  
} PFStatisticsStatisticsUpdateEventConfig;  
```
  
### Members  
  
**`eventType`** &nbsp; [PFEventType](../../pftypes/enums/pfeventtype.md)  
  
The event type to emit when statistics are updated.
  
  
## Requirements  
  
**Header:** PFStatisticsTypes.h
  
## See also  
[PFStatisticsTypes members](../pfstatisticstypes_members.md)  

  
  
