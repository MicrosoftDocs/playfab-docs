---
author: jasonsandlin
title: "PFEventPipelineTelemetryKeyConfig"
description: "Configuration struct that defines the properties required for using Telemetry Key."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFEventPipelineTelemetryKeyConfig  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfeventpipeline/structs/pfeventpipelinetelemetrykeyconfig)

Configuration struct that defines the properties required for using Telemetry Key.  

## Syntax  
  
```cpp
struct PFEventPipelineTelemetryKeyConfig {  
    const char* telemetryKey;  
    PFServiceConfigHandle serviceConfigHandle;  
}  
```
  
### Members  
  
**`telemetryKey`** &nbsp; const char*  
*is null-terminated*  
  
The Key created to send PlayFab event requests without an associated entity.
  
**`serviceConfigHandle`** &nbsp; PFServiceConfigHandle  
  
Service Config to be used with telemetry key.
  
  
## Requirements  
  
**Header:** PFEventPipeline.h
  
## See also  
[PFEventPipeline members](../pfeventpipeline_members.md)  

  
  
