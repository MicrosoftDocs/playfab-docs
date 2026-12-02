---
author: jasonsandlin
title: "PFMultiplayerServerListBuildSummariesResponse"
description: "PFMultiplayerServerListBuildSummariesResponse data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: "11/13/2026"
---

# PFMultiplayerServerListBuildSummariesResponse  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfmultiplayerservertypes/structs/pfmultiplayerserverlistbuildsummariesresponse)

PFMultiplayerServerListBuildSummariesResponse data model.  

## Syntax  
  
```cpp
typedef struct PFMultiplayerServerListBuildSummariesResponse {  
    PFMultiplayerServerBuildSummary const* const* buildSummaries;  
    uint32_t buildSummariesCount;  
    int32_t pageSize;  
    const char* skipToken;  
} PFMultiplayerServerListBuildSummariesResponse;  
```
  
### Members  
  
**`buildSummaries`** &nbsp; [PFMultiplayerServerBuildSummary](pfmultiplayerserverbuildsummary.md) const* const*  
*may be nullptr*  
  
(Optional) The list of build summaries for a title.
  
**`buildSummariesCount`** &nbsp; uint32_t  
  
Count of buildSummaries
  
**`pageSize`** &nbsp; int32_t  
  
The page size on the response.
  
**`skipToken`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The skip token for the paged response.
  
  
## Requirements  
  
**Header:** PFMultiplayerServerTypes.h
  
## See also  
[PFMultiplayerServerTypes members](../pfmultiplayerservertypes_members.md)  

  
  
