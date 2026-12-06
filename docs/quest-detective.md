# Quest Detective

I worked on Quest Detective during my engineering internship at Untapped Talent. It is a commercial game, so its source code is private. This reflection explains how I handled sign-in and lobby membership when a player opened an invitation directly.

[Project overview](../README.md) / [Engineering tickets](../TICKETS.md#quest-detective)

## Overview

My contribution to Quest Detective focused on access to lobby creation and participation. I worked within the game’s existing React application and sign-in service.

## Business Challenge

A player might open a lobby directly and the client needed time to resolve the sign-in state. An authenticated player also needed to belong to the lobby they were trying to open.

## My Contributions

- Added a route guard that waits for authentication and directs signed-out users to sign in for protected entry points.
- Added a separate check for membership of the selected lobby once the player’s account and the lobby data were ready.
- Connected form validation, sign-in feedback and successful post-sign-in navigation to the existing application services.

## Tech Stack

React, React Router, TypeScript, Firebase Authentication and Vite.

## System Architecture

```mermaid
flowchart TD
    I[Protected entry] --> A{Account resolved?}
    A -->|Pending| L[Loading]
    A -->|Signed out| S[Sign in]
    A -->|Signed in| M{Existing lobby?}
    M -->|No| C[Create lobby route]
    M -->|Yes| Q{Membership resolved?}
    Q -->|Pending| L
    Q -->|Eligible| P[Render lobby]
    Q -->|Ineligible| R[Redirect or reject]
```

This diagram covers client routing and rendering, not the backend's security guarantees.

## Engineering Decisions

I separated authentication from lobby membership. Resolving the account was the first decision. A lobby route then checked whether that account belonged to the selected lobby before showing it.

## Technical Challenges

Authentication and lobby state arrive asynchronously. I used a loading state while those checks resolved to avoid rendering the lobby or redirecting during initial state restoration.

## Outcomes

I implemented client-side sign-in checks for lobby creation and membership checks before entry to the target lobby.

Merge and rollout are unverified. The evidence covers the client entry points.

## Reflection

The important distinction is between an unresolved asynchronous result and a resolved rejection. I would make those states explicit in the route contract instead of relying on independent boolean checks whose initial values might be misleading.

I would also keep client entry checks separate from the authoritative data-access boundary. Future integration should agree on membership and permissions with the backend owner, including what happens after membership changes. The direct-link scenario is a useful acceptance case because refresh exposes authentication and membership loading in a way ordinary navigation may not.
