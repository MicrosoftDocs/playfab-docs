---
title: ScriptExecutionError
author: joannaleecy
description: ScriptExecutionError data type.
ms.author: jenelleb
ms.date: 02/19/2019
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# ScriptExecutionError

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/data-types/scriptexecutionerror)

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|Error|String|Error code, such as CloudScriptNotFound, JavascriptException, CloudScriptFunctionArgumentSizeExceeded, CloudScriptAPIRequestCountExceeded, CloudScriptAPIRequestError, or CloudScriptHTTPRequestError|
|Message|String|Details about the error|
|StackTrace|String|Point during the execution of the script at which the error occurred, if any|
