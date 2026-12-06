# Detective Games — Engineering Reflection

During my engineering internship at Untapped Talent, I worked on player-facing features in Trait Detective and Quest Detective. These are commercial games, so their source code remains private. This reflection covers how I connected staff-published research to the lobby, coordinated feedback for Hidden Gem and handled lobby entry as account and membership data loaded.

- [Trait Detective](docs/trait-detective.md) · Lobby research and the Hidden Gem interaction.
- [Quest Detective](docs/quest-detective.md) · Sign-in and membership checks for the lobby.
- [Engineering tickets](TICKETS.md)

## My Contributions

- Built the Trait Detective research tab that reads published resources from the staff workflow. It handles empty, single-resource and multi-resource states with selection and artwork loading.
- Designed and implemented the initial Hidden Gem interaction, then refined the cursor, crown and ripple feedback.
- Added authentication checks for Quest Detective lobby creation and entry, plus a separate membership check for existing lobbies. Connected the validated login form to the entry flow.

## Overview

I worked across two player-facing games in Untapped Talent's Detective suite. Trait Detective was the focus of my content and game interaction work. In Quest Detective, I worked on the lobby entry flow.

## Business Challenge

Trait Detective players needed to find research before a session and recognise a special event while playing. In Quest Detective, a player entering a lobby needed a clear experience while the application resolved account and membership state.

## Tech Stack

React, React Router, TypeScript, Firebase and Vite.

## System Architecture

```mermaid
flowchart LR
    R[Published research] --> L[Trait Detective lobby]
    E[Game event] --> B[Trait Detective board] --> F[Visual and sound feedback]
    Q[Quest Detective entry] --> A[Account state] --> M[Lobby membership check] --> P[Player lobby]
```

## Engineering Decisions

Trait Detective's lobby reads published resources for its game from the content maintained by staff. Game feedback follows the state of a single event so the board, avatar, overlay and sound stay in step. In Quest Detective, account verification precedes a lobby-specific membership check.

## Technical Challenges

The research tab had to work with zero, one or many resources. Hidden Gem feedback crossed multiple UI layers and needed to reset after the interaction. The Quest lobby needed to distinguish a still-loading account or membership from a resolved state that should redirect the player.

## Outcomes

**Merged.** The Trait Detective lobby integrated research published in Game Admin and kept the selected resource’s cover, content and link together.

**Implemented.** Authored changes cover the initial Hidden Gem interaction, follow-up visual feedback and Quest Detective lobby access checks. Production rollout is unverified.

## Reflection

- **Test publishing and game feedback separately.** I would follow one research entry from a hidden draft to a published resource, then check that the link follows the active carousel item. For Hidden Gem, I would exercise successive events from two seats and check that the board, crown, ripple and avatar identify the right player and clear afterwards.
- **Exercise both lobby loading orders.** I would test a direct invitation with identity resolving first and membership resolving first, for signed-out users, members and non-members. I would verify server enforcement separately from routing behaviour.
