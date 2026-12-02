---
author: jasonsandlin
title: "PFCloudScriptEventHubFunctionModel"
description: "Contains details about a registered Azure Function triggered by an event hub. No callable PlayFab Services C API returns it."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/13/2026
---

# PFCloudScriptEventHubFunctionModel  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfcloudscripttypes/structs/pfcloudscripteventhubfunctionmodel)

Contains details about a registered Azure Function triggered by an event hub.  

## Syntax  
  
```cpp
typedef struct PFCloudScriptEventHubFunctionModel {  
    const char* connectionString;  
    const char* eventHubName;  
    const char* functionName;  
} PFCloudScriptEventHubFunctionModel;  
```
  
### Members  
  
**`connectionString`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The connection string for the event hub.
  
**`eventHubName`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The name of the event hub that triggers the Azure Function.
  
**`functionName`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The name the function was registered under.
  
  
## Remarks

No callable PlayFab Services C API returns this model. `PFCloudScriptListEventHubFunctionsResult` contains an array of pointers to these models, but its result-retrieval function is disabled by `#if 0` in `PFCloudScript.h`.

## Requirements  
  
**Header:** PFCloudScriptTypes.h
  
## See also  
[PFCloudScriptTypes members](../pfcloudscripttypes_members.md)  

  
  
