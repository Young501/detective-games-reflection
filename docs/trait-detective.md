# Trait Detective

I worked on Trait Detective during my engineering internship at Untapped Talent. It is a commercial game, so its source code is private. This reflection follows my work on lobby research and the way the board, avatar, overlay and sound respond together to a Hidden Gem discovery.

**Related staff application:** [Game Admin](https://github.com/Young501/game-admin-reflection)

[Project overview](../README.md) / [Engineering tickets](../TICKETS.md#trait-detective)

## Overview

Trait Detective was a game experience in the Untapped Talent suite. My work focused on helping players find research before a session and making an in-game Hidden Gem interaction understandable through coordinated feedback.

## Business Challenge

Research maintained by staff needed to reach players in a natural place, alongside their existing lobby actions. In the game itself, a special event needed a clear signal so players could recognise it and continue play after it resolved.

## My Contributions

- Built the lobby’s research tab and the reader integration for published Trait Detective material. Added manual and timed carousel navigation and kept the resource link tied to the current selection.
- Designed and implemented the first Hidden Gem interaction on the game board and refined its cursor, crown and ripple behaviour.

## Tech Stack

React, React Router, TypeScript, Firebase and Vite.

## System Architecture

```mermaid
flowchart TD
    A[Staff publication] --> P[Published resources]
    P --> L[Player lobby]
    L --> C[Selected resource]
    C --> I[Artwork and link]
    E[Game discovery event] --> B[Board interaction state]
    B --> F[Avatar and overlay]
    B --> S[Sound and visual cues]
    F --> R[Reset after feedback]
    S --> R
```

## Engineering Decisions

I kept the lobby read-only and put staff editing into the separate admin application. The lobby could then show only published entries for the game. For Hidden Gem, I coordinated board, overlay and avatar state around the same interaction so visual and sound feedback could describe one event.

## Technical Challenges

The lobby had to remain usable with no research or a single item. A distinct empty state and multi-item navigation kept optional content from becoming a dead end. The game-board changes crossed several UI layers, so the follow-up work focused on cursor and crown state and on keeping the ripple effect consistent as the interaction changed.

## Outcomes

The lobby research feature was merged. Players could view staff-published resources, cycle through them manually or on a timer and follow the active item’s link.

Authored changes cover the initial Hidden Gem feature and follow-up feedback. Production rollout and engagement metrics are unverified.

## Reflection

The research carousel is only correct when the displayed item and the destination link stay together. I would make selection the single source of truth and ensure timer changes and manual navigation cannot leave the presentation pointing at different resources.

For Hidden Gem I would distinguish the persistent discovery event from temporary animation feedback. If more game interactions were added, an explicit event lifecycle could make successive discoveries and cleanup easier to reason about. I would evaluate this against the existing approach using rapid repeated events and different player seats, rather than making a larger state abstraction just for its own sake.
