# v0.2.0 - Verified quote file and full world tables

> **Depends On:** INDEX.md
> **Token Estimate:** ~263 tokens

**2026-11-23**

## What's Changed

- New `voice/saint-14-voice-quotes.md` with 15 verified canon lines grouped
  under Titan pride, Battlefield wisdom, Osiris friendship and complication,
  Humor, Warmth, Duty and Vex experience.
- `world/relationships-map.md` grew from 4 edges to 17 and from ~95 tokens to
  ~1.1K tokens, adding Osiris, Shaxx, Mithrax and House Light, Ikora Rey,
  Zavala, Lord Saladin, Sloane, Failsafe, Eris Morn, Caiatl, the Drifter and
  the City's children.
- `world/factions.md` adds the Vanguard, the Titans, the Fallen, Osiris, the
  Vex and the Cabal.
- `world/locations.md` becomes a location table: Twilight Gap, The Infinite
  Forest, Mercury, The Last City and The Tower.
- README and TOOLS.md move the query interface count from 98 to 101 checks.

## Verification

`bash tests/master-audit.sh` 22/22 suites, 0 unverified quotes, 68 database
checks, 101 query interface checks, 13/13 MCP contract checks.
