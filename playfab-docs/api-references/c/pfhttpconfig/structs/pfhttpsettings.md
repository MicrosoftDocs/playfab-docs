---
author: jasonsandlin
title: "PFHttpSettings"
description: "Struct that defines generic HTTP settings for PlayFab HTTP requests. Currently holds settings to enable gzip compression on all SDK responses."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/13/2026
---

# PFHttpSettings  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfhttpconfig/structs/pfhttpsettings)

Struct that defines generic HTTP settings for PlayFab HTTP requests. Currently holds settings to enable gzip compression on all SDK responses.  

## Syntax  
  
```cpp
struct PFHttpSettings {  
    bool requestResponseCompression;  
}  
```
  
### Members  
  
**`requestResponseCompression`** &nbsp; bool  
  
Controls whether the SDK currently requests that incoming responses be compressed. Response compression is enabled by specifying the Accept-Encoding Header as "application/gzip". In order to decompress a compressed response provided by an API endpoint HCHttpCallResponseSetGzipCompressed must be called prior to calling HCHttpCallPerformAsync.
  
  
## Requirements  
  
**Header:** PFHttpConfig.h
  
## See also  
[PFHttpConfig members](../pfhttpconfig_members.md)  

  
  
