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
flowchart LR
    R[Protected entry] --> A[Authentication state]
    A --> L[Sign-in for anonymous users]
    A --> C[Create lobby for authenticated users]
    A --> M[Membership check for existing lobby] --> P[Player lobby]
```

## Engineering Decisions

I separated authentication from lobby membership. Resolving the account was the first decision. A lobby route then checked whether that account belonged to the selected lobby before showing it.

## Technical Challenges

Authentication and lobby state arrive asynchronously. I used a loading state while those checks resolved to avoid rendering the lobby or redirecting during initial state restoration.

## Outcomes

I implemented client-side sign-in checks for lobby creation and membership checks before entry to the target lobby.

Merge and rollout are unverified. The evidence covers the client entry points.

## Reflection

- **Include loading order in invitation checks.** I would open a direct lobby link in a new tab and independently delay Firebase identity and membership data. Eligible players should not be redirected early, and non-members should never see the lobby while either check is pending.
- **Check access and sign-in separately.** I would cover invalid credentials, return to the requested lobby after sign-in and a successful sign-in without membership. I would also verify the corresponding data-access controls with the backend owner.
