---
author: jasonsandlin
title: "PFDataFinalizeFileUploadsAsync"
description: "Finalize file uploads to an entity's profile."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFDataFinalizeFileUploadsAsync  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfdata/functions/pfdatafinalizefileuploadsasync)

Finalize file uploads to an entity's profile.  

## Syntax  
  
```cpp
HRESULT PFDataFinalizeFileUploadsAsync(  
    PFEntityHandle entityHandle,  
    const PFDataFinalizeFileUploadsRequest* request,  
    XAsyncBlock* async  
)  
```  
  
### Parameters  
  
**`entityHandle`** &nbsp; PFEntityHandle  
  
PFEntityHandle to use for authentication.  
  
**`request`** &nbsp; [PFDataFinalizeFileUploadsRequest*](../../pfdatatypes/structs/pfdatafinalizefileuploadsrequest.md)  
  
Populated request object.  
  
**`async`** &nbsp; XAsyncBlock*  
*_Inout_*  
  
XAsyncBlock for the async operation.  
  
  
### Return value
Type: HRESULT
  
Result code for this API operation.
  
## Remarks  
  
This API is available on all platforms. Finalizes the upload of the requested files. Verifies that the files have been successfully uploaded and moves the file pointers from pending to live. See also FileAbortFileUploadsAsync, FileDeleteFilesAsync, FileGetFilesAsync, FileInitiateFileUploadsAsync. When the asynchronous task is complete, call [PFDataFinalizeFileUploadsGetResultSize](pfdatafinalizefileuploadsgetresultsize.md) and [PFDataFinalizeFileUploadsGetResult](pfdatafinalizefileuploadsgetresult.md) to get the result.
  
## Requirements  
  
**Header:** PFData.h
  
## See also  
[PFData members](../pfdata_members.md)  

  
  
