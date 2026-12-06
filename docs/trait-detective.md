# Trait Detective

I worked on Trait Detective during my engineering internship at Untapped Talent. It is a commercial game, so its source code is private. This reflection follows my work on lobby research and the way the board, avatar, overlay and sound respond together to a Hidden Gem discovery.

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
flowchart LR
    A[Game Admin] --> P[Published research records] --> L[Trait Detective lobby]
    E[Game event] --> B[Board state] --> F[Overlay, avatar and sound feedback]
```

## Engineering Decisions

I kept the lobby read-only and put staff editing into the separate admin application. The lobby could then show only published entries for the game. For Hidden Gem, I coordinated board, overlay and avatar state around the same interaction so visual and sound feedback could describe one event.

## Technical Challenges

The lobby had to remain usable with no research or a single item. A distinct empty state and multi-item navigation kept optional content from becoming a dead end. The game-board changes crossed several UI layers, so the follow-up work focused on cursor and crown state and on keeping the ripple effect consistent as the interaction changed.

## Outcomes

The lobby research feature was merged. Players could view staff-published resources, cycle through them manually or on a timer and follow the active item’s link.

Authored changes cover the initial Hidden Gem feature and follow-up feedback. Production rollout and engagement metrics are unverified.

## Reflection

- **Verify the carousel through to the link.** With zero, one or several entries, I would check that a stale timer cannot interrupt a manual selection, that image and link follow the active item, and that re-entering the lobby starts only one timer.
- **Give shared results and temporary feedback their own checks.** I would test consecutive discoveries from different seats, rapid repetition and animation completion. The shared discovery should identify the correct player, while the crown and ripple should appear in the right place and then clear.
