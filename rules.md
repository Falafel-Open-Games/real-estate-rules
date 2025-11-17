# Game Rules

This document describes a set of basic constants that can be used on the initial configuration of a real-estate game based on the mechanics of buying properties, collecting rent from other players and managing in-game money in order to avoid bankrupcy.

Game server instances can override this suggestions and tweak most of the values below.

## Players

The game is a turn-based game, where each game session can be played by the minimum of `MIN_PLAYERS` and the maximum of `MAX_PLAYERS` players.

Source: `src/defaults.gd`

## Board

All players on a session shares one game board, that has `TOTAL_BOARD_SPACES` spaces in a loop, with one of the spaces being the "starting point" positioned at index `STARTING_POINT_INDEX`.

Source: `src/defaults.gd`

## Initial State

### Currency and bill denominations

Each player starts with the same balance of `INITIAL_PLAYER_BALANCE` units of the in-game currency, distributted in bills with different denominations `BillDenomination` and the initial distribution of bill amounts `INITIAL_PLAYER_BILLS`.

Source: `src/bill_amount.gd`, `src/enums.gd`, `src/defaults.gd`

## Turns Cycle

Each game session starts with an ordered list of players IDs. This starting order is the sequence of players turns and will be maintained for the whole game. After the last player's turn, a new round begins, the turn goes to the first player again and so on.

Source: `src/game_session.gd`

## Player States

Each player has a set of actions that can only be performed when it's their turn. On the start of a turn, the player can be in one of the following states `PlayerState`: `FREE_TO_MOVE`, `MOVEMENT_BLOCKED`, `DISCONNECTED`, `GAME_LOST`

Source: `src/enums.gd`

