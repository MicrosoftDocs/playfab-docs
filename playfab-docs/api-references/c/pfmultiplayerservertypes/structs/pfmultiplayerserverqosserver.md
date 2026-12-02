---
author: jasonsandlin
title: "PFMultiplayerServerQosServer"
description: "PFMultiplayerServerQosServer data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFMultiplayerServerQosServer  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfmultiplayerservertypes/structs/pfmultiplayerserverqosserver)

PFMultiplayerServerQosServer data model.  

## Syntax  
  
```cpp
typedef struct PFMultiplayerServerQosServer {  
    const char* region;  
    const char* serverUrl;  
} PFMultiplayerServerQosServer;  
```
  
### Members  
  
**`region`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The region the QoS server is located in.
  
**`serverUrl`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The QoS server URL.
  
  
## Requirements  
  
**Header:** PFMultiplayerServerTypes.h
  
## See also  
[PFMultiplayerServerTypes members](../pfmultiplayerservertypes_members.md)  

  
  
