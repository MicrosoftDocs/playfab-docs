---
author: jasonsandlin
title: "PFMultiplayerServerListQosServersForTitleResponse"
description: "PFMultiplayerServerListQosServersForTitleResponse data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: "11/13/2026"
---

# PFMultiplayerServerListQosServersForTitleResponse  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfmultiplayerservertypes/structs/pfmultiplayerserverlistqosserversfortitleresponse)

PFMultiplayerServerListQosServersForTitleResponse data model.  

## Syntax  
  
```cpp
typedef struct PFMultiplayerServerListQosServersForTitleResponse {  
    int32_t pageSize;  
    PFMultiplayerServerQosServer const* const* qosServers;  
    uint32_t qosServersCount;  
    const char* skipToken;  
} PFMultiplayerServerListQosServersForTitleResponse;  
```
  
### Members  
  
**`pageSize`** &nbsp; int32_t  
  
The page size on the response.
  
**`qosServers`** &nbsp; [PFMultiplayerServerQosServer](pfmultiplayerserverqosserver.md) const* const*  
*may be nullptr*  
  
(Optional) The list of QoS servers.
  
**`qosServersCount`** &nbsp; uint32_t  
  
Count of qosServers
  
**`skipToken`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The skip token for the paged response.
  
  
## Requirements  
  
**Header:** PFMultiplayerServerTypes.h
  
## See also  
[PFMultiplayerServerTypes members](../pfmultiplayerservertypes_members.md)  

  
  
