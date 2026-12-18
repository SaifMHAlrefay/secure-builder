# Game security

## The one principle: the server is the authority

Anything that runs on the player's machine can be read and changed: memory, network messages,
local files, client scripts, timers. The client may **request** actions and **display** state;
the server **decides** outcomes (damage, currency, loot, purchases, progression, position limits).
Anti-cheat software is a supplement; server authority is the foundation.

## Roblox (Creator Docs → Scripting → Security)

- **Every RemoteEvent/RemoteFunction handler validates everything the client sends**, in layers:
  1. *Type and structure*: right type, finite numbers (reject NaN/inf), string length caps,
     tables with expected keys only (exploiters send huge or malformed payloads).
  2. *Value*: within allowed ranges; item IDs exist in a server-side table; quantities positive.
  3. *Context/permission*: is the player alive, near the shop, owner of the item, allowed to
     open that door, holding enough currency **on the server's record**?
  4. *Rate*: cap how often each remote can be used per player (token bucket per player per remote).
- **Never** send "give me 100 coins" or "deal 50 damage to player X". Send intent ("I fired from
  here toward there"); the server checks ammo, cooldown, line of sight/raycast, distance with a
  latency tolerance, team rules, then applies effects.
- Don't trust client-reported position for anything valuable (teleport/speed checks: compare
  distance moved per second with the character's maximum speed plus tolerance).
- `RemoteFunction:InvokeClient` can hang the server if the client never replies — avoid it or
  wrap with timeouts.
- **Server-side detection and consequences**: heuristics (impossible action cadence, values above
  theoretical maxima) → log and kick; never ban based only on client-side checks (exploiters can
  spoof them); quietly neutralise exploit effects first.
- **DataStores**: write with `UpdateAsync` (read-modify-write) not blind `SetAsync`; session-lock
  player data to prevent duplication across servers (the ProfileStore community module
  implements this); retry with backoff inside request budgets; save on `PlayerRemoving` and
  `game:BindToClose`; keep versioned schemas; validate loaded data.
- **Purchases**: grant developer products in `MarketplaceService.ProcessReceipt`, record
  `PurchaseId` to make grants idempotent, return `PurchaseGranted` only after the grant is
  saved, otherwise `NotProcessedYet` so Roblox retries.
- **Free models and plugins** can contain backdoors (hidden `require(assetId)` calls, obfuscated
  scripts) — audit before use; search for `require(` with numeric IDs and `getfenv`/`loadstring`.
- Keep sensitive logic in `ServerScriptService`/`ServerStorage`; `ReplicatedStorage` and
  `LocalScript`s are visible to clients.
- Respect Roblox policies (paid random items, age guidelines) — breaking them is also a
  platform-security risk to the experience. See the game-design skill if installed.

## Unreal Engine

- Use the **server-authoritative** Gameplay Framework: game rules in `AGameModeBase` (exists only
  on the server); replicated state in `GameState`/`PlayerState`; client requests via
  `UFUNCTION(Server, Reliable, WithValidation)` RPCs where `_Validate` rejects impossible input
  (returning false disconnects the client) and `_Implementation` re-checks game rules.
- Character Movement Component already does server-side movement correction; keep its
  `MaxWalkSpeed`/network smoothing tolerances tight; custom movement (e.g. swinging) must be
  replicated through saved moves, not trusted client positions.
- Gameplay Ability System: predicted abilities still need server validation of costs/cooldowns.
- Don't ship secrets (API keys, store credentials) in packaged builds — `.pak` files can be
  extracted; call your own backend instead.
- Single-player offline games: anti-cheat mostly doesn't matter; protect only online leaderboards
  (validate scores server-side, sanity-check run times) and purchases.

## Web games (three.js, etc.)

- All client JS is public. Leaderboards: never accept a raw score; submit a replay/inputs or
  server-tracked session events and recompute or sanity-check (time, possible max).
- Use WebSocket servers that own game state for multiplayer; rate-limit messages; validate
  every message with a schema.
- Never put API keys (LLM, payments) in the client bundle; proxy through your server with
  per-user limits.

## Economies and purchases (any platform)

- Single source of truth for currency on the server; all changes as logged transactions
  (who, what, why, before/after) so duplication bugs can be traced and rolled back.
- Idempotent purchase handling (receipt IDs), and reconcile with the store's records.
- Watch for dupes: trading systems, disconnect timing, concurrent sessions, rollback on save
  failure. Load-test trades and saves.
- Rate-limit and cap rewards per time window; alert on outliers (top 0.1% earners).
- Paid random items: server-side RNG only; publish odds where required.
