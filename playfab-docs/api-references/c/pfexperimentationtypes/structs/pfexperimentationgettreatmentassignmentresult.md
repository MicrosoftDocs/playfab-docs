---
author: jasonsandlin
title: "PFExperimentationGetTreatmentAssignmentResult"
description: "PFExperimentationGetTreatmentAssignmentResult data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFExperimentationGetTreatmentAssignmentResult  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfexperimentationtypes/structs/pfexperimentationgettreatmentassignmentresult)

PFExperimentationGetTreatmentAssignmentResult data model.  

## Syntax  
  
```cpp
typedef struct PFExperimentationGetTreatmentAssignmentResult {  
    PFTreatmentAssignment const* treatmentAssignment;  
} PFExperimentationGetTreatmentAssignmentResult;  
```
  
### Members  
  
**`treatmentAssignment`** &nbsp; [PFTreatmentAssignment](../../pftypes/structs/pftreatmentassignment.md) const*  
*may be nullptr*  
  
(Optional) Treatment assignment for the entity.
  
  
## Requirements  
  
**Header:** PFExperimentationTypes.h
  
## See also  
[PFExperimentationTypes members](../pfexperimentationtypes_members.md)  

  
  
