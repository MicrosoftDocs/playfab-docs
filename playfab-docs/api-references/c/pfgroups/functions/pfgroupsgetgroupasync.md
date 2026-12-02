---
author: jasonsandlin
title: "PFGroupsGetGroupAsync"
description: "Gets information about a group and its roles"
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFGroupsGetGroupAsync  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfgroups/functions/pfgroupsgetgroupasync)

Gets information about a group and its roles  

## Syntax  
  
```cpp
HRESULT PFGroupsGetGroupAsync(  
    PFEntityHandle entityHandle,  
    const PFGroupsGetGroupRequest* request,  
    XAsyncBlock* async  
)  
```  
  
### Parameters  
  
**`entityHandle`** &nbsp; PFEntityHandle  
  
PFEntityHandle to use for authentication.  
  
**`request`** &nbsp; [PFGroupsGetGroupRequest*](../../pfgroupstypes/structs/pfgroupsgetgrouprequest.md)  
  
Populated request object.  
  
**`async`** &nbsp; XAsyncBlock*  
*_Inout_*  
  
XAsyncBlock for the async operation.  
  
  
### Return value
Type: HRESULT
  
Result code for this API operation.
  
## Remarks  
  
This API is available on all platforms. Returns the ID, name, role list and other non-membership related information about a group. See also GroupUpdateGroupAsync. When the asynchronous task is complete, call [PFGroupsGetGroupGetResultSize](pfgroupsgetgroupgetresultsize.md) and [PFGroupsGetGroupGetResult](pfgroupsgetgroupgetresult.md) to get the result.
  
## Requirements  
  
**Header:** PFGroups.h
  
## See also  
[PFGroups members](../pfgroups_members.md)  

  
  
