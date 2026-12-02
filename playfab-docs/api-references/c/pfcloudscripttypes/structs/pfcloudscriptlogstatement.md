---
author: jasonsandlin
title: "PFCloudScriptLogStatement"
description: "PFCloudScriptLogStatement data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFCloudScriptLogStatement  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfcloudscripttypes/structs/pfcloudscriptlogstatement)

PFCloudScriptLogStatement data model.  

## Syntax  
  
```cpp
typedef struct PFCloudScriptLogStatement {  
    PFJsonObject data;  
    const char* level;  
    const char* message;  
} PFCloudScriptLogStatement;  
```
  
### Members  
  
**`data`** &nbsp; [PFJsonObject](../../pftypes/structs/pfjsonobject.md)  
  
(Optional) Optional object accompanying the message as contextual information.
  
**`level`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) 'Debug', 'Info', or 'Error'.
  
**`message`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Message property.
  
  
## Requirements  
  
**Header:** PFCloudScriptTypes.h
  
## See also  
[PFCloudScriptTypes members](../pfcloudscripttypes_members.md)  

  
  
