---
author: jasonsandlin
title: "PFMultiplayerServerPort"
description: "PFMultiplayerServerPort data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFMultiplayerServerPort  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfmultiplayerservertypes/structs/pfmultiplayerserverport)

PFMultiplayerServerPort data model.  

## Syntax  
  
```cpp
typedef struct PFMultiplayerServerPort {  
    const char* name;  
    int32_t num;  
    PFMultiplayerServerProtocolType protocol;  
} PFMultiplayerServerPort;  
```
  
### Members  
  
**`name`** &nbsp; const char*  
*is null-terminated*  
  
The name for the port.
  
**`num`** &nbsp; int32_t  
  
The number for the port.
  
**`protocol`** &nbsp; [PFMultiplayerServerProtocolType](../enums/pfmultiplayerserverprotocoltype.md)  
  
The protocol for the port.
  
  
## Requirements  
  
**Header:** PFMultiplayerServerTypes.h
  
## See also  
[PFMultiplayerServerTypes members](../pfmultiplayerservertypes_members.md)  

  
  
