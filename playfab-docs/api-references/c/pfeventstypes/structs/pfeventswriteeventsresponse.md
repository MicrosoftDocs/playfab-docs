---
author: jasonsandlin
title: "PFEventsWriteEventsResponse"
description: "PFEventsWriteEventsResponse data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFEventsWriteEventsResponse  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfeventstypes/structs/pfeventswriteeventsresponse)

PFEventsWriteEventsResponse data model.  

## Syntax  
  
```cpp
typedef struct PFEventsWriteEventsResponse {  
    const char* const* assignedEventIds;  
    uint32_t assignedEventIdsCount;  
} PFEventsWriteEventsResponse;  
```
  
### Members  
  
**`assignedEventIds`** &nbsp; const char* const*  
*may be nullptr*  
  
(Optional) The unique identifiers assigned by the server to the events, in the same order as the events in the request. Only returned if FlushToPlayStream option is true.
  
**`assignedEventIdsCount`** &nbsp; uint32_t  
  
Count of assignedEventIds
  
  
## Requirements  
  
**Header:** PFEventsTypes.h
  
## See also  
[PFEventsTypes members](../pfeventstypes_members.md)  

  
  
