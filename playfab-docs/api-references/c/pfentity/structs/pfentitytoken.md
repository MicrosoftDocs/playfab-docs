---
author: jasonsandlin
title: "PFEntityToken"
description: "PlayFab EntityToken and its expiration time. Used to authenticate PlayFab service calls."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFEntityToken  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfentity/structs/pfentitytoken)

PlayFab EntityToken and its expiration time. Used to authenticate PlayFab service calls.  

## Syntax  
  
```cpp
typedef struct PFEntityToken {  
    const char* token;  
    time_t const* expiration;  
} PFEntityToken;  
```
  
### Members  
  
**`token`** &nbsp; const char*  
  
The token used to set X-EntityToken for all entity based API calls.
  
**`expiration`** &nbsp; time_t const*  
  
(Optional) The time the token will expire, if it is an expiring token, in UTC.
  
  
## Requirements  
  
**Header:** PFEntity.h
  
## See also  
[PFEntity members](../pfentity_members.md)  

  
  
