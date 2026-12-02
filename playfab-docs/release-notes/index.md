---
title: PlayFab Services SDK Release Notes 2026
author: Vicodex
description: PlayFab Services SDK Release Notes for 2026.
ms.author: victorku
ms.date: "11/19/2026"
ms.topic: article
ms.service: azure-playfab
keywords: playfab, development, release, apis, features
ms.localizationpriority: medium
---
# PlayFab Services SDK Release Notes 2026

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/release-notes/index)

## 260922

Date: September 22, 2026

- Added the `IssuerId` field to `UserPsnInfo` in the Admin, Client, and Server APIs, which reports the PlayStation Network issuer environment that an account is keyed under.
- Updated `IssuerId` and `SandboxId` descriptions for `GetPlayFabIDsFromPSNAccountIDs` and `GetPlayFabIDsFromPSNOnlineIDs` in the Client and Server APIs, and for `LinkPSNId` in the Server API, to clarify that sandbox membership is per account and that a mismatched value returns a null `PlayFabId` instead of an error.
- Added the `GameSecretReferences` field to the `GetBuild` response in the Multiplayer API.
- Added the `AccountNotFound` and `InvalidNamespaceMismatch` error codes to account link, unlink, and server login calls in the Server API.
- Added the `LinkedAccountAlreadyClaimed` error code to `LinkTwitchAccount` in the Server API.
- Removed the `InsightsManagementNewActiveEventExportLimitInvalid` error code from `SetPerformance` in the Insights API, and clarified that `ActiveEventExports` is always zero.

## 260805

Date: August 5, 2026

- Added IP ban management to the Admin API with `CreateIPBan`, `UpdateIPBan`, `RevokeIPBan`, `GetIPBansForIP`, and `GetIPBansForTitle`, which support both single IP addresses and CIDR ranges.
- Added the optional `AuthVersion` field to `LinkPSNAccount` and `LoginWithPSN` requests in the Client and Server APIs to select the PlayStation Network authentication version.
- Added the optional `SandboxId` field to `GetPlayFabIDsFromPSNAccountIDs` and `GetPlayFabIDsFromPSNOnlineIDs` in the Client and Server APIs, and to `LinkPSNId` in the Server API.
- Added the optional `Issuer` field to `GetPlayFabIDsFromNintendoServiceAccountIds` in the Client and Server APIs to scope lookups to a Nintendo environment.
- Added 27 Azure regions to the `AzureRegion` enum in the Multiplayer API, including `CanadaEast`, `UkWest`, `SpainCentral`, `ItalyNorth`, `PolandCentral`, and `IsraelCentral`.
- Added the `CatalogBadRequest` error code to `CreateActionsOnPlayersInSegmentTask` in the Admin API.
- Added the `PSNNextGenNotConfiguredForTitle` and `InvalidNintendoIssuer` error codes across multiple APIs.

## 260526

Date: May 26, 2026

- Removed deprecated `GetPlayersInSegment` request and response models from the Admin and Server APIs.
- Added `GetSegmentPlayerCount` request and response models to the Admin and Server APIs.
- Added `NewsStatus` enum and `Status` field support for `AddNews` in the Admin API.
- Updated `GetEntityToken` documentation in the Authentication API and marked the optional `Entity` request field for deprecation.
- Removed retired error codes across multiple APIs as part of deprecation cleanup.

## 260512

Date: May 12, 2026

- Added `UnlinkApple` and `UnlinkGameCenterAccount` to the Server API
- Added `EntityIsNotAMember` and `InvalidEntityTypeForAggregation` errors to `UpdateStatistics` in the Progression API
- Added `StatisticVersionIncrementNotAllowedWhileLinked` error code across multiple APIs
- Updated Data, Groups, and Profiles API concurrency-control descriptions for profile and group version checks
- Added error codes for new service errors

## 260424

Date: April 24, 2026

- Added `ProductDisabledForTitle` error code to multiple calls in the Multiplayer and Events APIs
- Added `GetPlayersInSegmentRetired` error code to segmented-player retrieval in the Admin and Server APIs
- Added `EventSinkResourceMisconfigured` error code in the Admin API
- Updated Economy API `GetTransactionHistory` documentation to clarify limits (50 events by default, or 250 with response compression)
- Updated Progression API `GetFriendLeaderboardForEntity` request example

## 260410

Date: April 10, 2026

- Added `ValidateApiPolicy` to the Admin API
- Added `ExportPlayersInSegment` and `GetSegmentExport` to the Server API
- Added `AggregationTargetEntityKeys` field to statistic update requests in the Progression API
- Added `WestUs3` Azure region to the Multiplayer API
- Added new VM families and sizes to the Multiplayer API (`Fasv6`, `Fasv7`, `Fadsv7`, `Eadsv5`, `Eadsv6`, `Eadsv7`, `Dadsv7`)
- Added error codes for new service errors

## 260327

Date: March 27, 2026

- Added `IncludeStatistics` parameter to `GetEntityProfile` and `GetEntityProfiles` in the Profiles API
- Added `StatisticsColumnDetails` field to entity profile response in the Profiles API
- Added `LastUpdated` field to `GetPolicy` response in the Admin API
- Added `Warnings` field to `UpdatePolicy` response in the Admin API
- Updated documentation for `GetPolicy` and `UpdatePolicy` request parameters in the Admin API
- Added `PreconditionFailed` error code to `GetInventoryItems` and `TransferInventoryItems` in the Economy API
- Added `StatisticUpdateNotAllowedWhileLinked` error code to the Progression API
- Added error codes for new service errors

## 260313

Date: March 13, 2026

- Renamed the `GetPlayersInSegmentDeprecated` error code to `GetPlayersInSegmentRetired`
- Updated the `GetFriendsList` documentation in the Client and Server APIs to clarify XBOX friend's behavior
- Updated the `FindFriendLobbies` documentation in the Multiplayer API to clarify mutual friends requirement
- Added the `ProductDisabledForTitle` error code to multiple calls across the Client, Server, Admin, and Experimentation APIs
- Added error codes for new service errors

## 260227

Date: February 27, 2026

- Added `ProductDisabledForTitle` error code to multiple calls across the Client, Server, and Admin APIs
- Added error codes for new service errors

## 260213

Date: February 13, 2026

- Added `AddOrUpdateContactEmail` to the Server API
- Added PubSub connection lifetime extension support to the Multiplayer API
- Added error codes for new service errors

## 260123

Date: January 23, 2026

- Removed `GetMicrosoftStoreAccessTokens` from the Economy API
- Added error codes for new service errors

## 260109

Date: January 9, 2026

- Added the following calls to the Server API:
  - `UnlinkFacebookAccount`
  - `UnlinkFacebookInstantGamesId`
- Added error codes for new service errors
