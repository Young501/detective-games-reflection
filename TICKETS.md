# Engineering tickets / Detective Games

[Project overview](README.md)

**Reading guide:** Merged means a change was integrated into source history; Implemented describes recorded implementation work; Feature branch or Development iteration indicates work whose final integration is not established here; Technical review and Research do not imply implementation. Verified locally, Verified workflow and Deployment checks recorded indicate the specific checks described, not a comprehensive assurance of production behaviour.

**Acceptance vs evidence:** Acceptance criteria are illustrative scenarios unless the evidence section specifically reports a completed check. Example data is fictional; source code, private issue links and internal records are excluded.

**Record type:** Retrospective engineering work log. IDs were assigned for this portfolio; they are not original issue-tracker IDs. The entries cover features, fixes, reviews and research, not a count of independently shipped tickets.

- [Trait Detective](#trait-detective)
- [Quest Detective](#quest-detective)

## Start here — selected engineering decisions

- [TRAIT-01 — Show published research in the player lobby](#trait-01)
- [TRAIT-02 — Implement the first Hidden Gem board interaction](#trait-02)
- [TRAIT-05 — Coordinate the Hidden Gem crown reveal across the board](#trait-05)
- [QUEST-02 — Check lobby membership after sign-in](#quest-02)

---

## Trait Detective

These tickets cover the player-facing Trait Detective lobby and game board.

<a name="trait-01"></a>

### TRAIT-01 · Show published research in the player lobby

**Merged**

**Problem**

Staff could maintain research in Game Admin, but players needed a clear way to find it while getting ready for a game.

**My contribution / approach**

I built the lobby tab and the read-side integration against the published game research. The component handled loading, empty and single-entry states, navigated multiple entries and opened the selected resource’s link. The read query scoped content to the game and published status.

**Acceptance criteria**

- A published synthetic Trait Detective resource appears in the lobby and opens the configured destination.
- A draft item or an item associated with another game does not appear in this view.
- With no entries the tab shows its empty state. With multiple entries the selected item and its link stay in sync.

**Evidence and scope**

The authored lobby research change is in the merged history. The staff-side publication was delivered separately in Game Admin.

<a name="trait-02"></a>

### TRAIT-02 · Implement the first Hidden Gem board interaction

**Implemented**

**Problem**

The game board needed recognisable feedback when a Hidden Gem event occurred. Overlay, avatar and sound effects had to describe the same event.

**My contribution / approach**

I designed the first interaction and wired the board, gem state, overlay, avatar treatment and sound feedback. The feature changes coordinated feedback around a game event while the board remained the place players returned to.

**Acceptance criteria**

- Trigger a synthetic eligible event and observe the intended visual and audio sequence.
- An ordinary game event does not trigger the Hidden Gem feedback.
- When the effect resolves, the normal board continues in the expected state.

**Evidence and scope**

An authored commit records the initial board state, feedback and asset implementation.

<a name="trait-03"></a>

### TRAIT-03 · Refine board and cursor cues during Hidden Gem

**Implemented**

**Problem**

After the first implementation, visual cues could be out of sync with the interaction state and make it harder to read the result.

**My contribution / approach**

I refined the magnifying-glass cursor and the surrounding prompt and board controls during the interaction. I kept these affordances aligned with whether the player was actively using Hidden Gem.

**Acceptance criteria**

- The expected cursor appears in the relevant interaction state and resets after resolution.
- The surrounding game prompt and board show the expected interaction state while the cue is active.
- Leaving the interaction restores the cursor and normal board controls.

**Evidence and scope**

The authored cursor and board follow-up substantiates the changes. TRAIT-05 covers coordination of the crown and ripple with player state.

<a name="trait-04"></a>

### TRAIT-04 · Handle research carousel transitions and small resource sets

**Merged**

**Problem**

The lobby could receive zero, one or multiple published resources. A carousel designed only for a populated set would leave empty controls or inconsistent selection.

**My contribution / approach**

I connected the published resource data to loading and empty UI, preloaded available resource artwork and managed previous, next and automatic rotation when multiple items were available. The selected resource determines the link that opens.

**Acceptance criteria**

- No resources yields a clear empty state, and one resource remains usable without carousel controls.
- With several synthetic entries, next and previous change both the image/content and its destination consistently.
- Manual interaction and automatic rotation leave the selected index in range after a data change.

**Evidence and scope**

The authored lobby research change and its merged implementation contain this behaviour. The data-change scenario is proposed for replay.

<a name="trait-05"></a>

### TRAIT-05 · Coordinate the Hidden Gem crown reveal across the board

**Implemented**

**Problem**

Updating only the avatar or only its overlay could show cues for different players or leave a completed event looking active.

**My contribution / approach**

I used follow-up board, avatar and animation changes to coordinate the crown popup and ripple with the current Gem state. I kept the core event and the transient visual feedback separate so the board could proceed after the reveal.

**Acceptance criteria**

- The intended synthetic player receives the crown and ripple when the event resolves.
- A new event shows the appropriate feedback for its player without retaining the previous player’s effect.
- After the reveal, ordinary board prompts and controls remain usable.

**Evidence and scope**

Authored follow-ups cover cursor, crown and ripple coordination.

## Quest Detective

This case describes the verified lobby entry scope of the Quest Detective change.

<a name="quest-01"></a>

### QUEST-01 · Require an authenticated lobby entry

**Implemented**

**Problem**

Opening a protected entry from a bookmark or invitation could happen before the app knew whether the player had an active account.

**My contribution / approach**

I added a React route guard that waits for authentication to resolve and directs signed-out visitors to sign in. I connected it to lobby creation and existing lobby entry. The guard separates unresolved account state from a confirmed signed-out result.

**Acceptance criteria**

- While account state is loading, the protected lobby view and its actions stay hidden.
- A signed-out visitor reaches sign-in when opening a protected lobby entry.
- After resolving an authenticated account, the guard yields to the next step of the applicable lobby entry flow.

**Evidence and scope**

The authored change covers client routing for creation and lobby entry, plus login-form changes.

<a name="quest-02"></a>

### QUEST-02 · Check lobby membership after sign-in

**Implemented**

**Problem**

A signed-in player could still be outside the selected lobby. The membership decision needed to wait for lobby data rather than using a loading result.

**My contribution / approach**

I added a lobby-specific check behind authentication. The authenticated account is compared with the resolved lobby membership before rendering the player lobby. I kept loading and rejected membership as separate UI outcomes.

**Acceptance criteria**

- A synthetic signed-in member can enter their lobby after membership resolves.
- An authenticated user outside that lobby is directed away from the protected lobby view.
- A missing lobby and a still-loading lobby each produce the appropriate result.

**Evidence and scope**

The authored change separates authentication and client membership routing. These are two parts of the same change, not independent backend security checks.

<a name="quest-03"></a>

### QUEST-03 · Connect validated sign-in to the protected lobby workflow

**Implemented**

**Problem**

A route guard can identify signed-out players, but they still need a working sign-in path and feedback when submitted credentials or input are rejected.

**My contribution / approach**

I connected the Quest Detective form to existing user validation and the sign-in service. The success path leaves the form and returns players to the normal application entry. The lobby router continues to own its identity and membership decisions.

**Acceptance criteria**

- Invalid form input shows validation feedback before sign-in proceeds.
- A rejected sign-in leaves the form usable for another attempt.
- After successful sign-in, the player can continue into their eligible lobby through the normal route.

**Evidence and scope**

The login form changes are part of the authored lobby-access commit. Direct game routes were outside the verified scope.
