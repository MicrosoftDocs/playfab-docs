---
author: jdeweyMSFT
title: "PartyRegion"
description: "Represents a Party library region."
ms.author: jdewey
ms.topic: reference
ms.service: azure-playfab
ms.date: 03/11/2022
---

# PartyRegion  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/networking/reference/structs/partyregion)

Represents a Party library region.  

## Syntax  
  
```cpp
struct PartyRegion {  
    char regionName[c_maxRegionNameStringLength + 1];  
    uint32_t roundTripLatencyInMilliseconds;  
}  
```
  
### Members  
  
**`regionName`** &nbsp; char[c_maxRegionNameStringLength + 1]  
  
The name of the Azure region, such as "eastus2".
  
This name is not localized to the current user's language, and showing the string directly in UI is not recommended outside of troubleshooting.
  
**`roundTripLatencyInMilliseconds`** &nbsp; uint32_t  
  
The round trip latency between the local device and the region's datacenter.
  
  
## Requirements  
  
**Header:** Party.h
  
## See also  
[Party members](../party_members.md)  

  
  
