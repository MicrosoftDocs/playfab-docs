---
author: jasonsandlin
title: "PFServiceConfigDuplicateHandle"
description: "Duplicates a PFServiceConfigHandle."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFServiceConfigDuplicateHandle  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfserviceconfig/functions/pfserviceconfigduplicatehandle)

Duplicates a PFServiceConfigHandle.  

## Syntax  
  
```cpp
HRESULT PFServiceConfigDuplicateHandle(  
    PFServiceConfigHandle handle,  
    PFServiceConfigHandle* duplicatedHandle  
)  
```  
  
### Parameters  
  
**`handle`** &nbsp; PFServiceConfigHandle  
  
ServiceConfig handle to duplicate.  
  
**`duplicatedHandle`** &nbsp; PFServiceConfigHandle*  
*output*  
  
The duplicated handle.  
  
  
### Return value
Type: HRESULT
  
Result code for this API operation.
  
## Remarks  
  
Both the duplicated handle and the original handle need to be closed with PFServiceConfigCloseHandle when they are no longer needed.
  
## Requirements  
  
**Header:** PFServiceConfig.h
  
## See also  
[PFServiceConfig members](../pfserviceconfig_members.md)  

  
  
