---
author: jasonsandlin
title: "PFMemIsUsingCustomMemoryFunctions"
description: "Determines if custom memory functions are being used."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFMemIsUsingCustomMemoryFunctions  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfplatform/functions/pfmemisusingcustommemoryfunctions)

Determines if custom memory functions are being used.  

## Syntax  
  
```cpp
HRESULT PFMemIsUsingCustomMemoryFunctions(  
    bool* isUsingCustomMemoryFunctions  
)  
```  
  
### Parameters  
  
**`isUsingCustomMemoryFunctions`** &nbsp; bool*  
*output*  
  
Indicates if custom memory functions are in use.  
  
  
### Return value
Type: HRESULT
  
HRESULT return code for this API operation.
  
  
## Requirements  
  
**Header:** PFPlatform.h
  
## See also  
[PFPlatform members](../pfplatform_members.md)  

  
  
