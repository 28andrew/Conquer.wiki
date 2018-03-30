# Using Conquer as a Skript Addon
Conquer, while it is also an API, it is also a Skript addon meaning that you can use all of the features its API offers inside a Skript script! 

## Working with players
You may notice that syntaxes take in the type `conquerplayer`s instead of `player`s or `offlineplayer`s. Lucky for you, Conquer will **automatically convert** both `player`s and `offlineplayer`s to `conquerplayer`s (and the opposite way too).
## Working with factions
The name of the type for factions is `conquerfaction`s (`conquer` prefix to avoid conflicts with other addons). A faction is a group of players that can claim land (while other addons may consider the wilderness, safe zones, and war zones to be factions, they aren't in Conquer). Here are some easy entry points to get a faction to work with:

- Getting the faction of a player (`[the] [current] faction of %conquerplayers%`, `%conquerplayers%'[s] [current] faction`)
- Getting a faction by name (`[the] faction[s] with (name|tag)[s] %strings%`)
- Getting a faction at a claim (will explain later) or location (`[the] faction[s] at %locations/conquerclaims%`)
- Getting all factions, which you can loop (`all [of] [the] factions`)
## Working with claims
The name of the type for claims is `conquerclaim`s. The type `chunk` wasn't used in anticipation of future implemented faction plugins having claims that don't conform to the chunk grid or allow 3D claiming within chunks. Chunks are **automatically converted** to claims and vice versa, so they may be used interchangeably. Here are some easy entry points to get a claim to work with:

- Just using a `chunk` if your factions plugin has claims that conform to chunks (may work with other types too if your faction plugin represents claims as another type besides `chunk`)
- Getting the claim at a location (`[the] claim at %location%`, `%location%'s claim`)
- Getting the claims of a faction (`[all] [of] [the] claim[s] of %conquerfactions%`, `%conquerfactions%'s claim[s]`)

## Saving players, factions, and claims
You can set variables (even global ones) to players, factions, or even claims and they will be saved (even cross-restart). Players will usually be saved by their UUIDs, factions will be usually saved via their internal IDs (not names), and claims will be usually saved by what represents them (usually chunk X and Z coordinates).