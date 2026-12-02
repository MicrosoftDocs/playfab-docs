---
author: jasonsandlin
title: "Services C API overview - PFProfiles.h"
description: "Services C API overview - PFProfiles.h"
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# Services C API overview - PFProfiles.h

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfprofiles/pfprofiles_members)
  
## Functions  

| Function | Description |  
| --- | --- |  
| [PFProfilesGetProfileAsync](functions/pfprofilesgetprofileasync.md) | Retrieves the entity's profile. |  
| [PFProfilesGetProfileGetResult](functions/pfprofilesgetprofilegetresult.md) | Gets the result of a successful PFProfilesGetProfileAsync call. |  
| [PFProfilesGetProfileGetResultSize](functions/pfprofilesgetprofilegetresultsize.md) | Get the size in bytes needed to store the result of a GetProfile call. |  
| [PFProfilesGetProfilesAsync](functions/pfprofilesgetprofilesasync.md) | Retrieves the entity's profile. |  
| [PFProfilesGetProfilesGetResult](functions/pfprofilesgetprofilesgetresult.md) | Gets the result of a successful PFProfilesGetProfilesAsync call. |  
| [PFProfilesGetProfilesGetResultSize](functions/pfprofilesgetprofilesgetresultsize.md) | Get the size in bytes needed to store the result of a GetProfiles call. |  
| [PFProfilesGetTitlePlayersFromMasterPlayerAccountIdsAsync](functions/pfprofilesgettitleplayersfrommasterplayeraccountidsasync.md) | Retrieves the title player accounts associated with the given master player account. |  
| [PFProfilesGetTitlePlayersFromMasterPlayerAccountIdsGetResult](functions/pfprofilesgettitleplayersfrommasterplayeraccountidsgetresult.md) | Gets the result of a successful PFProfilesGetTitlePlayersFromMasterPlayerAccountIdsAsync call. |  
| [PFProfilesGetTitlePlayersFromMasterPlayerAccountIdsGetResultSize](functions/pfprofilesgettitleplayersfrommasterplayeraccountidsgetresultsize.md) | Get the size in bytes needed to store the result of a GetTitlePlayersFromMasterPlayerAccountIds call. |  
| [PFProfilesSetProfileLanguageAsync](functions/pfprofilessetprofilelanguageasync.md) | Updates the entity's language. The precedence hierarchy for communication to the player is Title Player Account language, Master Player Account language, and then title default language if the first two aren't set or supported. |  
| [PFProfilesSetProfileLanguageGetResult](functions/pfprofilessetprofilelanguagegetresult.md) | Gets the result of a successful PFProfilesSetProfileLanguageAsync call. |  
| [PFProfilesSetProfileLanguageGetResultSize](functions/pfprofilessetprofilelanguagegetresultsize.md) | Get the size in bytes needed to store the result of a SetProfileLanguage call. |  
| [PFProfilesSetProfilePolicyAsync](functions/pfprofilessetprofilepolicyasync.md) | Sets the profiles access policy |  
| [PFProfilesSetProfilePolicyGetResult](functions/pfprofilessetprofilepolicygetresult.md) | Gets the result of a successful PFProfilesSetProfilePolicyAsync call. |  
| [PFProfilesSetProfilePolicyGetResultSize](functions/pfprofilessetprofilepolicygetresultsize.md) | Get the size in bytes needed to store the result of a SetProfilePolicy call. |  
