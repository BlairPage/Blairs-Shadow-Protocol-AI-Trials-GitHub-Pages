# Game Architecture

## Runtime

Pure client-side JavaScript and HTML Canvas. `requestAnimationFrame` drives simulation and rendering. No build tool or backend. The main update loop calls `physics()` for player input or agent input; the same function powers headless agent experiments.

## Level structure

Eight levels are generated from the `worlds` array. Each level specifies a theme, length, hazard locations, repair terminal and extraction portal. Each run begins with three health points. Collisions, fragment pickups, repairs, and portal completion affect score.

## Decision agents

`agentAction(state, policy)` accepts the current simulation state and returns movement/jump/repair decisions. `reactive` jumps when a hazard is close; `cautious` jumps earlier and can hesitate; `predictive` simulates possible immediate action outcomes and chooses a safer move when necessary. These are local algorithmic agents, not machine-learning models.

`benchmark()` executes the same `physics()` function headlessly for multiple seeded trials. The displayed scores, rates, and tick counts are computed at runtime. The simulation uses a 1-tick step per benchmark iteration. The player loop uses delta-time scaled physics, so human and agent demonstrations are comparable in rules, but not identical in input cadence.

## Storage and security

Only local high scores are saved to `localStorage`. Dynamic score names come from a fixed level list and are escaped for HTML. No secrets or credentials are embedded. If adding a hosted AI model, use a separate authenticated server-side proxy; do not embed API keys in GitHub Pages.

## Extension ideas

Add sprite sheets, more hazards, checkpoint mechanics, achievements, accessibility options, and verified online leaderboards using a separate service. Test bot policies on fixed scenarios before publishing comparative performance claims.
