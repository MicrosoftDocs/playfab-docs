---
author: vicodex
title: ChatMessageType
description: The type of a chat message.
ms.author: victorku
ms.topic: reference
ms.service: azure-playfab
ms.date: 06/22/2020
---

# ChatMessageType

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/networking/unity-party-api-reference/enums/partyunitychatmessagetype)

The type of a chat message.

## Syntax

```csharp
public enum ChatMessageType
{
    Text,
    SpeechToText,
    TextToSpeech
}
```

## Constants

| **Constant** | **Description** |
| --- | --- |
| **Text** | The standard type of text chat message. |
| **SpeechToText** | A chat message that was transcribed into text, using speech-to-text technology. |
| **TextToSpeech** | An audio chat message that was synthesized, using text-to-speech technology. |
