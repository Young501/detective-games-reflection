# Detective Games — Engineering Reflection

During my engineering internship at Untapped Talent, I worked on player-facing features in Trait Detective and Quest Detective. These are commercial games, so their source code remains private. This reflection covers how I connected staff-published research to the lobby, coordinated feedback for Hidden Gem and handled lobby entry as account and membership data loaded.

[Trait Detective](docs/trait-detective.md) · [Quest Detective](docs/quest-detective.md) · **Related system:** [Game Admin](https://github.com/Young501/game-admin-reflection) · [Engineering work log](TICKETS.md) — [TRAIT-01](TICKETS.md#trait-01), [TRAIT-02](TICKETS.md#trait-02), [TRAIT-05](TICKETS.md#trait-05), [QUEST-02](TICKETS.md#quest-02).

## My role and stack

I implemented the research tab and its loading, empty and selection states, designed the initial game-board event feedback and refined the coordinated visual cues. I also implemented client route checks and sign-in handling for the Quest Detective lobby.

**Stack:** React, React Router, TypeScript, Firebase and Vite.

## Engineering decisions

### Published content has a producer and a consumer

Staff maintain research resources in Game Admin; the player lobby reads eligible published content. My work on the player side kept the current cover, text and link tied to one selected item. Optional content should not make the entire lobby unusable, so zero, one and multiple entries have distinct behaviour.

### One game event, multiple UI effects

Hidden Gem is a special game-board discovery that uses visual and sound cues. Rather than treating the cursor, board, avatar and overlay as unrelated features, I coordinated them around the same event and refined their reset behaviour. The challenge is to avoid feedback from a previous interaction affecting the next one.

### Authentication is not membership

```mermaid
flowchart TD
    I[Direct lobby link] --> A{Identity resolved?}
    A -->|Pending| L[Loading]
    A -->|Signed out| S[Sign in]
    A -->|Signed in| M{Lobby membership resolved?}
    M -->|Pending| L
    M -->|Member| P[Render lobby]
    M -->|Not a member| R[Redirect or reject]
```

A player can be signed in without belonging to a particular lobby. I separated those checks and waited for the necessary state before routing. This is a client-side interaction boundary, not a claim about independent backend authorisation.

## Outcome

The Trait Detective research integration was merged with its staff-side counterpart. The Hidden Gem and Quest Detective changes are documented implementation work; production rollout is not asserted.

## Reflection

I would make temporary presentation state and persistent game state more explicit, so a delayed animation or rapid second discovery cannot reuse stale feedback. A small event-state model would help if the number of interactions grew.

For Quest Detective I would keep route state separate from authoritative data-access rules and agree on the expected states with the backend owner. A direct invitation is a good integration scenario because it exposes timing assumptions that ordinary in-app navigation hides.
