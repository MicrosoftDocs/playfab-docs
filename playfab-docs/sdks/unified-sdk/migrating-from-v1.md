---
title: "Migration Guide: PlayFab Standalone SDK (v1) to PlayFab Unified SDK (v2)"
author: edigonzales
description: Complete guide for migrating from PlayFab v1 SDKs to the new Unified SDK v2
ms.author: edigonzales
ms.date: "11/24/2026"
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playfab sdk, unified sdk, migration, v2
ms.localizationpriority: medium
---

# Migration Guide: PlayFab Standalone SDK (v1) to PlayFab Unified SDK (v2)

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/sdks/unified-sdk/migrating-from-v1)

This guide helps you migrate from the older PlayFab v1 SDKs to the new PlayFab Unified SDK v2. The unified SDK consolidates previously separate SDKs (Core, Services, Party, Multiplayer) into a single, integrated solution with improved interoperability and simplified authentication.

## Overview of changes

The PlayFab Unified SDK v2 introduces several key improvements:

- **Unified architecture**: All PlayFab services (Core, Services, Party, Multiplayer, GameSave) are integrated into a single SDK
- **Simplified authentication**: One login provides access to all PlayFab services through entity handles
- **Automatic token management**: No more manual token refresh or entity ID management
- **Improved interoperability**: Seamless communication between different PlayFab services
- **Streamlined project structure**: Single SDK installation instead of multiple separate packages

## Project structure changes

### For GDK users

**Legacy layout (GDK 2504 and earlier):**
- Separate extensions for each SDK component
- Individual include and library folders: PlayFab.Services.Cpp, PlayFab.Party.Cpp, PlayFab.Multiplayer.Cpp
- Each service had distinct ExtensionLibrary names in GDK
- Multiple downloads required for different PlayFab services from GitHub

**New layout (October 2025 GDK and later):**
- Single unified PlayFab SDK
- Platform-organized structure with subfolders (`xbox`, `windows`, etc.)
- All headers consolidated in one includes folder (Core, Services, Multiplayer, Party, GameSave)
- Combined libraries in unified lib folder

#### Updating your project references

During the transition period (October 2025 GDK), both old and new SDKs coexist. To migrate:

1. **Remove old references**: Delete references to PlayFab.Services.Cpp, PlayFab.Party.Cpp, and other individual SDK extensions
2. **Add unified reference**: Reference the new PlayFab Unified SDK or update include/library paths to the unified locations
3. **Plan for future**: Microsoft will remove old folders in future GDK releases (possibly by 2026), so update project files accordingly

### For GitHub/standalone users

- Replace multiple SDK downloads with the single unified SDK package
- Update project paths to use the new platform-organized folder structure


## Authentication and entity handling

The concept of entities and entity tokens exists in both versions, but how you use them has been simplified in v2.

### Token management changes

**PlayFab Standalone SDKs (v1) Approach:**
- Manual token retrieval using `PFAuthenticationGetEntityTokenAsync`
- Manual token refresh when tokens expire
- Passing entity ID and token strings to other services (for example, `partyManager.CreateLocalUser(entityId, titlePlayerEntityToken, &localUser)`)

**PlayFab Unified SDK (v2) Approach:**
- Automatic token management by the Core SDK
- Background token refresh before expiry
- Pass `PFEntityHandle` directly to other services (for example, `partyManager.CreateLocalUser(entityHandle, &localUser)`)

### Migration steps for authentication

1. **Remove manual token management**: Delete code that manually retrieves or checks PlayFab tokens
2. **Store entity handles**: Keep the `PFEntityHandle` from login and use it across all PlayFab services
3. **Update service calls**: Replace entity ID/token parameters with entity handles
4. **Handle re-authentication**: Use `PFAuthenticationReLogin*Async` APIs for re-authentication scenarios

## Breaking API changes by component

### PlayFab Core

**Migration Impact**: Minimal changes required

- Most Core service calls remain unchanged
- Update include paths to point to unified SDK headers

### PlayFab Services

**Migration Impact**: Minimal changes required

- Most Service calls remain unchanged
- Update include paths to point to unified SDK headers

### PlayFab Party (networking/voice)

**Migration Impact**: Small changes required

#### Initialization changes

**v1 Initialization:**
```cpp
PartyManager& partyManager = PartyManager::GetSingleton();
PartyError err = partyManager.Initialize("YOUR_PLAYFAB_TITLE_ID");
```

**v2 Initialization:**
```cpp
PartyManager& partyManager = PartyManager::GetSingleton();

PartyInitializationConfiguration partyInitConfig = {};
partyInitConfig.titleId = "YOUR_PLAYFAB_TITLE_ID";
partyInitConfig.audioTaskQueue = nullptr;
partyInitConfig.networkingTaskQueue = nullptr;

PartyError err = partyManager.Initialize(&partyInitConfig);
```

#### Local user creation changes

**v1 Approach:**
```cpp
PartyLocalUser* localUser = nullptr;
PartyError err = partyManager.CreateLocalUser(entityId, titlePlayerEntityToken, &localUser);
```

**v2 Approach:**
```cpp
PartyLocalUser* localUser = nullptr;
PartyError err = partyManager.CreateLocalUser(entityHandle, &localUser);
```

#### Migration steps for Party

1. **Update initialization**: Replace simple `PartyManager::Initialize()` call with configuration struct approach
2. **Remove token retrieval**: Delete any code that manually gets entity ID/token for Party
3. **Pass entity handles**: Use `PFEntityHandle` directly instead of string parameters
4. **Remove token refresh logic**: Delete code that periodically checks or refreshes Party tokens
5. **Update dependencies**: Ensure PlayFab Core is initialized before `PartyManager::Initialize()`
6. **Remove XBOX-specific calls**: Replace `PartyXblManagerInitialize()` with generic `PartyInitialize()` on XBOX

### PlayFab Multiplayer (Lobby & Matchmaking)

**Migration Impact**: Small changes required

Core concepts (Lobby, matchmaking Ticket) remain the same, but functions now expect entity handles instead of strings.

#### Lobby operations changes

**v1 Approach:**
```cpp
PFEntityKey newMember{ entityId, entityType };
HRESULT hr = PFMultiplayerJoinLobby(pfmHandle, &newMember, connectionString, &joinConfig, nullptr, &lobby);
```

**v2 Approach:**
```cpp
HRESULT hr = PFMultiplayerJoinLobbyWithEntityHandle(pfmHandle, entityHandle, connectionString, &joinConfig, nullptr, &lobby);
```

#### Migration steps for Multiplayer

1. **Update function calls**: Replace PlayFab ID and entity token parameters with `PFEntityHandle`
2. **Remove authentication steps**: Delete separate "Authenticate Multiplayer" calls
3. **Initialize explicitly**: Call `PFMultiplayerInitialize()` and potentially `PFMultiplayerStartProcessing()`
4. **Update matchmaking**: Use entity handles in matchmaking ticket creation

## General migration checklist

### Code updates

- [ ] **Update include paths**: Point to unified SDK include directory
- [ ] **Update library linking**: Link unified libraries instead of separate ones
- [ ] **Remove deprecated functions**: Delete calls to removed functions like `PartyManager::CreateLocalUserWithEntityType`
- [ ] **Replace manual token management**: Remove token caching and refresh logic
- [ ] **Update initialization order**: Ensure PlayFab Core initializes before other services

### Testing checklist

After migration, verify each subsystem:

- [ ] **Authentication**: Login returns valid entity handle
- [ ] **Lobby operations**: Create/join lobbies work correctly
- [ ] **Party networking**: Players can connect and communicate across machines
- [ ] **Error handling**: All PlayFab calls handle errors appropriately
- [ ] **Multi-user scenarios**: Multiple local users work if applicable

### Common issues and solutions

**Compiler errors about missing parameters**: 
- Check if function signatures changed to require `PFEntityHandle`
- Ensure you're passing the entity handle instead of string IDs

**Runtime authentication failures**:
- Verify PlayFab Core is initialized before other services
- Check that login completes before creating local users in Party/Multiplayer

**Performance regressions**:
- Rare, but verify v2 doesn't introduce issues in performance-critical code paths

## Benefits of migration

### Code simplification

- **Reduced complexity**: Remove workaround code for v1's service separation
- **Unified error handling**: All PlayFab services use consistent error reporting
- **Centralized authentication**: One login flow for all PlayFab features

### Improved interoperability

- **Seamless integration**: Adding new PlayFab features requires minimal setup
- **Better multi-user support**: Unified SDK handles multiple local users more effectively
- **Consistent entity model**: Same authentication approach across all services

### Future-proofing

- **Active development**: v2 is the actively maintained version
- **New features**: Future PlayFab capabilities will target the unified SDK
- **Long-term support**: v1 SDKs will eventually be deprecated

## Next steps

1. **Update project structure**: Migrate to unified SDK layout
2. **Refactor authentication**: Implement entity handle-based approach
3. **Test thoroughly**: Validate all PlayFab functionality works correctly
4. **Clean up code**: Remove deprecated v1 workarounds and manual token management
5. **Monitor performance**: Ensure migration doesn't introduce performance issues

For additional help, refer to the PlayFab Unified SDK documentation and samples for your specific platform.