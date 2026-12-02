---
author: jasonsandlin
title: "PFMemoryHooks"
description: "Struct encapsulating memory hooks."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFMemoryHooks  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfplatform/structs/pfmemoryhooks)

Struct encapsulating memory hooks.  

## Syntax  
  
```cpp
typedef struct PFMemoryHooks {  
    PFMemAllocFunction* alloc;  
    PFMemFreeFunction* free;  
} PFMemoryHooks;  
```
  
### Members  
  
**`alloc`** &nbsp; PFMemAllocFunction*  
  
Custom allocation hook.
  
**`free`** &nbsp; PFMemFreeFunction*  
  
Custom free hook.
  
## Remarks  
  
Both hooks must be set at the same time.
  
## Requirements  
  
**Header:** PFPlatform.h
  
## See also  
[PFPlatform members](../pfplatform_members.md)  

  
  
