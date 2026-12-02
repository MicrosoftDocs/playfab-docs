---
author: jasonsandlin
title: "PFGetHttpSettings"
description: "Gets the current generic HTTP settings for the SDK."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFGetHttpSettings  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfhttpconfig/functions/pfgethttpsettings)

Gets the current generic HTTP settings for the SDK.  

## Syntax  
  
```cpp
HRESULT PFGetHttpSettings(  
    PFHttpSettings* settings  
)  
```  
  
### Parameters  
  
**`settings`** &nbsp; [PFHttpSettings*](../structs/pfhttpsettings.md)  
*output*  
  
Pointer to generic settings that will be populated.  
  
  
### Return value
Type: HRESULT
  
Result code for this API operation.
  
  
## Requirements  
  
**Header:** PFHttpConfig.h
  
## See also  
[PFHttpConfig members](../pfhttpconfig_members.md)  

  
  
