---
author: jasonsandlin
title: "PFAuthenticationEntityTokenResponse"
description: "PFAuthenticationEntityTokenResponse data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFAuthenticationEntityTokenResponse  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfauthenticationtypes/structs/pfauthenticationentitytokenresponse)

PFAuthenticationEntityTokenResponse data model.  

## Syntax  
  
```cpp
typedef struct PFAuthenticationEntityTokenResponse {  
    PFEntityKey const* entity;  
    const char* entityToken;  
    time_t const* tokenExpiration;  
} PFAuthenticationEntityTokenResponse;  
```
  
### Members  
  
**`entity`** &nbsp; PFEntityKey const*  
*may be nullptr*  
  
(Optional) The entity id and type.
  
**`entityToken`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The token used to set X-EntityToken for all entity based API calls.
  
**`tokenExpiration`** &nbsp; time_t const*  
*may be nullptr*  
  
(Optional) The time the token will expire, if it is an expiring token, in UTC.
  
  
## Requirements  
  
**Header:** PFAuthenticationTypes.h
  
## See also  
[PFAuthenticationTypes members](../pfauthenticationtypes_members.md)  

  
  
