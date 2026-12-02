---
author: jasonsandlin
title: "PFInventoryExecuteInventoryOperationsAsync"
description: "Execute a list of Inventory Operations. A maximum list of 50 operations can be performed by a single request. There is also a limit to 300 items that can be modified/added in a single request. For example, adding a bundle with 50 items counts as 50 items modified. All operations must be done within a single inventory collection. This API has a reduced RPS compared to an individual inventory operation with Player Entities limited to 60 requests in 90 seconds."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFInventoryExecuteInventoryOperationsAsync  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfinventory/functions/pfinventoryexecuteinventoryoperationsasync)

Execute a list of Inventory Operations. A maximum list of 50 operations can be performed by a single request. There is also a limit to 300 items that can be modified/added in a single request. For example, adding a bundle with 50 items counts as 50 items modified. All operations must be done within a single inventory collection. This API has a reduced RPS compared to an individual inventory operation with Player Entities limited to 60 requests in 90 seconds.  

## Syntax  
  
```cpp
HRESULT PFInventoryExecuteInventoryOperationsAsync(  
    PFEntityHandle entityHandle,  
    const PFInventoryExecuteInventoryOperationsRequest* request,  
    XAsyncBlock* async  
)  
```  
  
### Parameters  
  
**`entityHandle`** &nbsp; PFEntityHandle  
  
PFEntityHandle to use for authentication.  
  
**`request`** &nbsp; [PFInventoryExecuteInventoryOperationsRequest*](../../pfinventorytypes/structs/pfinventoryexecuteinventoryoperationsrequest.md)  
  
Populated request object.  
  
**`async`** &nbsp; XAsyncBlock*  
*_Inout_*  
  
XAsyncBlock for the async operation.  
  
  
### Return value
Type: HRESULT
  
Result code for this API operation.
  
## Remarks  
  
This API is available on all platforms. Execute a list of Inventory Operations for an Entity. When the asynchronous task is complete, call [PFInventoryExecuteInventoryOperationsGetResultSize](pfinventoryexecuteinventoryoperationsgetresultsize.md) and [PFInventoryExecuteInventoryOperationsGetResult](pfinventoryexecuteinventoryoperationsgetresult.md) to get the result.
  
## Requirements  
  
**Header:** PFInventory.h
  
## See also  
[PFInventory members](../pfinventory_members.md)  

  
  
