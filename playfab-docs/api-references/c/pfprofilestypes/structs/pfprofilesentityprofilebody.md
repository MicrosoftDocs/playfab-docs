---
author: jasonsandlin
title: "PFProfilesEntityProfileBody"
description: "PFProfilesEntityProfileBody data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFProfilesEntityProfileBody  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfprofilestypes/structs/pfprofilesentityprofilebody)

PFProfilesEntityProfileBody data model.  

## Syntax  
  
```cpp
typedef struct PFProfilesEntityProfileBody {  
    const char* avatarUrl;  
    time_t created;  
    const char* displayName;  
    PFEntityKey const* entity;  
    const char* entityChain;  
    const char* const* experimentVariants;  
    uint32_t experimentVariantsCount;  
    PFProfilesEntityProfileFileMetadataDictionaryEntry const* files;  
    uint32_t filesCount;  
    const char* language;  
    PFEntityLineage const* lineage;  
    PFProfilesEntityDataObjectDictionaryEntry const* objects;  
    uint32_t objectsCount;  
    PFProfilesEntityPermissionStatement const* permissions;  
    uint32_t permissionsCount;  
    PFEntityStatisticValueDictionaryEntry const* statistics;  
    uint32_t statisticsCount;  
    PFStatisticColumnCollectionDictionaryEntry const* statisticsColumnDetails;  
    uint32_t statisticsColumnDetailsCount;  
    int32_t versionNumber;  
} PFProfilesEntityProfileBody;  
```
  
### Members  
  
**`avatarUrl`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Avatar URL for the entity.
  
**`created`** &nbsp; time_t  
  
The creation time of this profile in UTC.
  
**`displayName`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The display name of the entity. This field may serve different purposes for different entity types. i.e.: for a title player account it could represent the display name of the player, whereas on a character it could be character's name.
  
**`entity`** &nbsp; [PFEntityKey](../../pftypes/structs/pfentitykey-c.md) const*  
*may be nullptr*  
  
(Optional) The entity id and type.
  
**`entityChain`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The chain of responsibility for this entity. Use Lineage.
  
**`experimentVariants`** &nbsp; const char* const*  
*may be nullptr*  
  
(Optional) The experiment variants of this profile.
  
**`experimentVariantsCount`** &nbsp; uint32_t  
  
Count of experimentVariants
  
**`files`** &nbsp; PFProfilesEntityProfileFileMetadataDictionaryEntry const*  
*may be nullptr*  
  
(Optional) The files on this profile.
  
**`filesCount`** &nbsp; uint32_t  
  
Count of files
  
**`language`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The language on this profile.
  
**`lineage`** &nbsp; [PFEntityLineage](../../pftypes/structs/pfentitylineage.md) const*  
*may be nullptr*  
  
(Optional) The lineage of this profile.
  
**`objects`** &nbsp; PFProfilesEntityDataObjectDictionaryEntry const*  
*may be nullptr*  
  
(Optional) The objects on this profile.
  
**`objectsCount`** &nbsp; uint32_t  
  
Count of objects
  
**`permissions`** &nbsp; [PFProfilesEntityPermissionStatement](pfprofilesentitypermissionstatement.md) const*  
*may be nullptr*  
  
(Optional) The permissions that govern access to this entity profile and its properties. Only includes permissions set on this profile, not global statements from titles and namespaces.
  
**`permissionsCount`** &nbsp; uint32_t  
  
Count of permissions
  
**`statistics`** &nbsp; PFEntityStatisticValueDictionaryEntry const*  
*may be nullptr*  
  
(Optional) The statistics on this profile.
  
**`statisticsCount`** &nbsp; uint32_t  
  
Count of statistics
  
**`statisticsColumnDetails`** &nbsp; PFStatisticColumnCollectionDictionaryEntry const*  
*may be nullptr*  
  
(Optional) A mapping of statistic name to the columns defined in the corresponding definition.
  
**`statisticsColumnDetailsCount`** &nbsp; uint32_t  
  
Count of statisticsColumnDetails
  
**`versionNumber`** &nbsp; int32_t  
  
The version number of the profile in persistent storage at the time of the read. Used for optional optimistic concurrency during update.
  
  
## Requirements  
  
**Header:** PFProfilesTypes.h
  
## See also  
[PFProfilesTypes members](../pfprofilestypes_members.md)  

  
  
