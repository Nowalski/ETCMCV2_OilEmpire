# Tokens

The game currently revolves around four in-game resources plus one wider ecosystem token.

## ETCPOWv2

`ETCPOWv2` is the wider ecosystem token connected to the project.

Its main role is outside the core production chain, but it can have preferred utility in selected routes or ecosystem flows. For example, shipping routes can offer a better fee path when paying with `ETCPOWv2` instead of only game-side resources.

## OILX

`OILX` is the main in-game operating currency.

Players use `OILX` for things like:

- acquiring leases
- acquiring rigs
- maintenance and operational actions
- shipping fee paths where supported
- other empire actions as the game expands

## CRUDE

`CRUDE` is the raw resource your rigs produce.

It represents extraction output before refining.

## REF

`REF` is the refined output created from `CRUDE`.

It is part of the deeper industrial loop and is intended to be more advanced than simple raw extraction. `REF` can also be shipped through logistics routes to produce export settlement credit.

## BARRELCREDIT

`BARRELCREDIT` is export settlement credit.

Players earn it by completing REF shipments. A shipment locks refined output for a route duration, then allows the player to claim BARRELCREDIT when the route matures.

Players can use BARRELCREDIT for redemption offers and future utility systems. It is meant to feel like an export reputation / settlement layer, not just another simple fee token.

## Design Philosophy

The token model is built around utility and game actions.

- `OILX` is for operating and expanding
- `CRUDE` is what your infrastructure produces
- `REF` is what comes from industrial progression
- `BARRELCREDIT` is what comes from completed export logistics
- `ETCPOWv2` connects the game to the wider ecosystem and can receive preferred utility paths

The goal is to make the economy feel like a real production chain rather than disconnected tokens with no role.

## Simple Flow

```text
OILX -> leases + rigs -> CRUDE -> REF -> shipping route -> BARRELCREDIT -> redemption / utility
```

## Important Note

Game resources are part of gameplay systems. They should not be understood as promises of profit or guaranteed returns.
