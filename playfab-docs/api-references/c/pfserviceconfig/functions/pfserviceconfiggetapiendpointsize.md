---
author: jasonsandlin
title: "PFServiceConfigGetAPIEndpointSize"
description: "Gets the size of the buffer needed to hold the API endpoint for a service configuration."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFServiceConfigGetAPIEndpointSize  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfserviceconfig/functions/pfserviceconfiggetapiendpointsize)

Gets the size of the buffer needed to hold the API endpoint for a service configuration.  

## Syntax  
  
```cpp
HRESULT PFServiceConfigGetAPIEndpointSize(  
    PFServiceConfigHandle handle,  
    size_t* apiEndpointSize  
)  
```  
  
### Parameters  
  
**`handle`** &nbsp; PFServiceConfigHandle  
  
ServiceConfig handle.  
  
**`apiEndpointSize`** &nbsp; size_t*  
*output*  
  
Buffer size required for the API endpoint string (including null terminator).  
  
  
### Return value
Type: HRESULT
  
Result code for this API operation.
  
  
## Requirements  
  
**Header:** PFServiceConfig.h
  
## See also  
[PFServiceConfig members](../pfserviceconfig_members.md)  

  
  
