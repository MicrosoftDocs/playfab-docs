---
author: jasonsandlin
title: "PFPlayerDataManagementClientUpdatePlayerCustomPropertiesGetResult"
description: "Gets the result of a successful PFPlayerDataManagementClientUpdatePlayerCustomPropertiesAsync call."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFPlayerDataManagementClientUpdatePlayerCustomPropertiesGetResult  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfplayerdatamanagement/functions/pfplayerdatamanagementclientupdateplayercustompropertiesgetresult)

Gets the result of a successful PFPlayerDataManagementClientUpdatePlayerCustomPropertiesAsync call.  

## Syntax  
  
```cpp
HRESULT PFPlayerDataManagementClientUpdatePlayerCustomPropertiesGetResult(  
    XAsyncBlock* async,  
    PFPlayerDataManagementClientUpdatePlayerCustomPropertiesResult* result  
)  
```  
  
### Parameters  
  
**`async`** &nbsp; XAsyncBlock*  
*_Inout_*  
  
XAsyncBlock for the async operation.  
  
**`result`** &nbsp; [PFPlayerDataManagementClientUpdatePlayerCustomPropertiesResult*](../../pfplayerdatamanagementtypes/structs/pfplayerdatamanagementclientupdateplayercustompropertiesresult.md)  
*output*  
  
PFPlayerDataManagementClientUpdatePlayerCustomPropertiesResult object that will be populated with the result.  
  
  
### Return value
Type: HRESULT
  
Result code for this API operation. If the service call is unsuccessful, the result will be E_PF_PLAYER_CUSTOM_PROPERTIES_DUPLICATE_PROPERTY_NAME, E_PF_PLAYER_CUSTOM_PROPERTIES_PROPERTY_COUNT_TOO_HIGH, E_PF_PLAYER_CUSTOM_PROPERTIES_PROPERTY_NAME_IS_INVALID, E_PF_PLAYER_CUSTOM_PROPERTIES_PROPERTY_NAME_TOO_LONG, E_PF_PLAYER_CUSTOM_PROPERTIES_STRING_PROPERTY_VALUE_TOO_LONG, E_PF_PLAYER_CUSTOM_PROPERTIES_VALUE_IS_INVALID_TYPE, E_PF_PLAYER_CUSTOM_PROPERTIES_VERSION_MISMATCH, E_PF_PRODUCT_DISABLED_FOR_TITLE or any of the global PlayFab Service errors. See doc page "Handling PlayFab Errors" for more details on error handling.
  
  
## Requirements  
  
**Header:** PFPlayerDataManagement.h
  
## See also  
[PFPlayerDataManagement members](../pfplayerdatamanagement_members.md)  

  
  
