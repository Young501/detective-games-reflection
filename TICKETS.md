# Engineering tickets / Detective Games

[Project overview](README.md)

**Record type** · Retrospectively documented engineering work. The ticket identifiers were created for this portfolio. Delivery labels reflect the available evidence. Acceptance criteria describe expected results for a synthetic replay unless the verification notes record a historical result.

- [Trait Detective](#trait-detective)
- [Quest Detective](#quest-detective)

## Trait Detective

These tickets cover the player-facing Trait Detective lobby and game board.

### TRAIT-01 · Show published research in the player lobby

**Merged · Deployment unverified**

**Problem**

Staff could maintain research in Game Admin, but players needed a clear way to find it while getting ready for a game.

**My contribution and design decision**

I built the lobby tab and the read-side integration against the published game research. The component handled loading, empty and single-entry states, navigated multiple entries and opened the selected resource’s link. The read query scoped content to the game and published status.

**Acceptance criteria**

- A published synthetic Trait Detective resource appears in the lobby and opens the configured destination.
- A draft item or an item associated with another game does not appear in this view.
- With no entries the tab shows its empty state. With multiple entries the selected item and its link stay in sync.

**Verification and status**

The authored lobby research change is in the merged history. The staff-side publication was delivered separately in Game Admin.

### TRAIT-02 · Implement the first Hidden Gem board interaction

**Implemented · Deployment unverified**

**Problem**

The game board needed recognisable feedback when a Hidden Gem event occurred. Overlay, avatar and sound effects had to describe the same event.

**My contribution and design decision**

I designed the first interaction and wired the board, gem state, overlay, avatar treatment and sound feedback. The feature changes coordinated feedback around a game event while the board remained the place players returned to.

**Acceptance criteria**

- Trigger a synthetic eligible event and observe the intended visual and audio sequence.
- An ordinary game event does not trigger the Hidden Gem feedback.
- When the effect resolves, the normal board continues in the expected state.

**Verification and status**

An authored commit records the first implementation across board state, feedback and assets. Production rollout has not been verified.

### TRAIT-03 · Refine board and cursor cues during Hidden Gem

**Implemented · Deployment unverified**

**Problem**

After the first implementation, visual cues could be out of sync with the interaction state and make it harder to read the result.

**My contribution and design decision**

I refined the magnifying-glass cursor and the surrounding prompt and board controls during the interaction. I kept these affordances aligned with whether the player was actively using Hidden Gem.

**Acceptance criteria**

- The expected cursor appears in the relevant interaction state and resets after resolution.
- The surrounding game prompt and board show the expected interaction state while the cue is active.
- Leaving the interaction restores the cursor and normal board controls.

**Verification and status**

The authored cursor and board follow-up substantiates the changes. TRAIT-05 covers coordination of the crown and ripple with player state.

### TRAIT-04 · Handle research carousel transitions and small resource sets

**Merged · Deployment unverified**

**Problem**

The lobby could receive zero, one or multiple published resources. A carousel designed only for a populated set would leave empty controls or inconsistent selection.

**My contribution and design decision**

I connected the published resource data to loading and empty UI, preloaded available resource artwork and managed previous, next and automatic rotation when multiple items were available. The selected resource determines the link that opens.

**Acceptance criteria**

- No resources yields a clear empty state, and one resource remains usable without carousel controls.
- With several synthetic entries, next and previous change both the image/content and its destination consistently.
- Manual interaction and automatic rotation leave the selected index in range after a data change.

**Verification and status**

The authored lobby research change and its merged implementation contain this behaviour. The data-change scenario is proposed for replay.

### TRAIT-05 · Coordinate the Hidden Gem crown reveal across the board

**Implemented · Deployment unverified**

**Problem**

Updating only the avatar or only its overlay could show cues for different players or leave a completed event looking active.

**My contribution and design decision**

I used follow-up board, avatar and animation changes to coordinate the crown popup and ripple with the current Gem state. I kept the core event and the transient visual feedback separate so the board could proceed after the reveal.

**Acceptance criteria**

- The intended synthetic player receives the crown and ripple when the event resolves.
- A new event shows the appropriate feedback for its player without retaining the previous player’s effect.
- After the reveal, ordinary board prompts and controls remain usable.

**Verification and status**

Authored cursor/crown and ripple follow-ups provide the implementation evidence. Rollout remains unverified.

## Quest Detective

This case describes the verified lobby entry scope of the Quest Detective change.

### QUEST-01 · Require an authenticated lobby entry

**Implemented · Deployment unverified**

**Problem**

Opening a protected entry from a bookmark or invitation could happen before the app knew whether the player had an active account.

**My contribution and design decision**

I added a React route guard that waits for authentication to resolve and directs signed-out visitors to sign in. I connected it to lobby creation and existing lobby entry. The guard separates unresolved account state from a confirmed signed-out result.

**Acceptance criteria**

- While account state is loading, the protected lobby view and its actions stay hidden.
- A signed-out visitor reaches sign-in when opening a protected lobby entry.
- After resolving an authenticated account, the guard yields to the next step of the applicable lobby entry flow.

**Verification and status**

The authored authentication commit confirms protected creation and lobby entry in the router, plus login-form changes. Production rollout is unverified.

### QUEST-02 · Check lobby membership after sign-in

**Implemented · Deployment unverified**

**Problem**

A signed-in player could still be outside the selected lobby. The membership decision needed to wait for lobby data rather than using a loading result.

**My contribution and design decision**

I added a lobby-specific check behind authentication. The authenticated account is compared with the resolved lobby membership before rendering the player lobby. I kept loading and rejected membership as separate UI outcomes.

**Acceptance criteria**

- A synthetic signed-in member can enter their lobby after membership resolves.
- An authenticated user outside that lobby is directed away from the protected lobby view.
- A missing lobby and a still-loading lobby each produce the appropriate result.

**Verification and status**

The same authored change contains separate auth and lobby membership checks. These tickets describe two parts of that change. Backend enforcement needs independent confirmation.

### QUEST-03 · Connect validated sign-in to the protected lobby workflow

**Implemented · Deployment unverified**

**Problem**

A route guard can identify signed-out players, but they still need a working sign-in path and feedback when submitted credentials or input are rejected.

**My contribution and design decision**

I connected the Quest Detective form to existing user validation and the sign-in service. The success path leaves the form and returns players to the normal application entry. The lobby router continues to own its identity and membership decisions.

**Acceptance criteria**

- Invalid form input shows validation feedback before sign-in proceeds.
- A rejected sign-in leaves the form usable for another attempt.
- After successful sign-in, the player can continue into their eligible lobby through the normal route.

**Verification and status**

The login form changes are part of the authored lobby-access commit. Direct game routes were outside the verified scope.
