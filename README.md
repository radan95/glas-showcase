# Glas

**Dictation for macOS in Croatian/Serbian, in the app you are already using.**

"Glas" means "voice" in Croatian/Serbian.

> The source code is private. This page explains why the app exists and how I approached it.

## Why I built it

I wanted to dictate instead of type, but the subscriptions for dictation apps were too expensive for me.

I realized it would cost me much less to build my own app, connect it to a speech recognition service with my own API key, and pay only for what I use.

It worked. Glas is now one of the apps I use every day.

## How I approached it

**Pay for use, not for access.** There is no monthly plan. The cost follows how much I actually dictate.

**One key, no new window.** Dictation should not interrupt work. I press a key, speak and press it again, and the text goes where I was already writing.

**Made for my language.** The text comes out in Croatian/Serbian, in Latin script, and a personal vocabulary helps with names and technical terms.

**Stay out of the way.** A small indicator shows when Glas is listening. The microphone is off until I start dictating.

## What it does

- Dictates into other macOS apps with one key
- Writes Croatian/Serbian in Latin script
- Supports a personal vocabulary
- Shows its state in a small indicator
- Can keep a history, if the user turns it on

## From idea to daily tool

```mermaid
flowchart LR
    A["Subscriptions cost too much"] --> B["Build my own app"] --> C["Connect an API key"] --> D["Pay only for use"] --> E["Use it every day"]
```

## My part

I found the problem, chose the approach, defined how the app should work and tested it in my daily work. AI coding agents wrote the code under my direction. Speech recognition comes from an external AI service.

**Built with:** Swift

**Status:** working macOS app, in daily personal use, not publicly distributed
