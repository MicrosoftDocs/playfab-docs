---
author: vicodex
title: LobbySearchConfiguration.FilterString
description: LobbySearchConfiguration.FilterString
ms.author: victorku
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/23/2021
---

# LobbySearchConfiguration.FilterString property

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/unity-multiplayer-api-reference/PlayFab.Multiplayer/LobbySearchConfiguration/FilterString)

The query string used to filter which lobbies are returned in the search results.

```csharp
public string FilterString { get; set; }
```

## Remarks

This string is formatted in an OData-like filtering syntax.

Only the following operators are supported: "and" (logical and), "eq" (equal), "ne" (not equals), "ge" (greater than or equal), "gt" (greater than), "le" (less than or equal), and "lt" (less than).

The left-hand side of each OData logical expression should be either a search property key (e.g. string_key1, number_key3, etc) or one of the pre-defined search keys ([`LobbyMemberCountSearchKey`](../LobbyConstants/LobbyMemberCountSearchKey.md) or [`LobbyAmMemberSearchKey`](../LobbyConstants/LobbyAmMemberSearchKey.md)).

The left-hand side of each OData logical expression should be a search property key.

This string cannot exceed 500 characters.

Example: "string_key1 eq 'CaptureTheFlag' and number_key10 gt 50 and memberCount lt 5"

## See Also

* class [LobbySearchConfiguration](../LobbySearchConfiguration.md)
* namespace [PlayFab.Multiplayer](../../PlayFabMultiplayerSDK.md)

