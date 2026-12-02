---
author: jasonsandlin
title: "PFGroupsListGroupBlocksAsync"
description: "Lists all entities blocked from joining a group"
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFGroupsListGroupBlocksAsync  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfgroups/functions/pfgroupslistgroupblocksasync)

Lists all entities blocked from joining a group  

## Syntax  
  
```cpp
HRESULT PFGroupsListGroupBlocksAsync(  
    PFEntityHandle entityHandle,  
    const PFGroupsListGroupBlocksRequest* request,  
    XAsyncBlock* async  
)  
```  
  
### Parameters  
  
**`entityHandle`** &nbsp; PFEntityHandle  
  
PFEntityHandle to use for authentication.  
  
**`request`** &nbsp; [PFGroupsListGroupBlocksRequest*](../../pfgroupstypes/structs/pfgroupslistgroupblocksrequest.md)  
  
Populated request object.  
  
**`async`** &nbsp; XAsyncBlock*  
*_Inout_*  
  
XAsyncBlock for the async operation.  
  
  
### Return value
Type: HRESULT
  
Result code for this API operation.
  
## Remarks  
  
This API is available on all platforms. Lists all entities blocked from joining a group. A list of blocked entities is returned See also GroupBlockEntityAsync, GroupUnblockEntityAsync. When the asynchronous task is complete, call [PFGroupsListGroupBlocksGetResultSize](pfgroupslistgroupblocksgetresultsize.md) and [PFGroupsListGroupBlocksGetResult](pfgroupslistgroupblocksgetresult.md) to get the result.
  
## Requirements  
  
**Header:** PFGroups.h
  
## See also  
[PFGroups members](../pfgroups_members.md)  

  
  
