The software is composed of Player, slot machine, item shop, random number generator, event, and sound handler classes. We may need to break these out per the design report's suggestion.

## Domain Model
The **domain model** consists of `Player`, `SlotMachine`, `ItemShop`, `SoundHandler`, `RandomNumGenerator`, and `Events`.
* `Player` tracks a player's money, inventory, and debt amounts.
* `SlotMachine` is broadly responsible for pattern recognition and payout.
* `ItemShop` sells the user items in exchange for money.
* `SoundHandler` plays sounds when appropriate.
* `Events` handles event occurrence; what events have happened, what can happen, when they will happen, etc.

***

### Player
Manages the player’s state, including current money, debt, and item inventory. It provides methods to update funds and check if debt requirements are met.

### SlotMachine
The core of the game. It handles spin logic, identifies winning patterns (e.g., three-of-a-kind), and calculates payouts.

### ItemShop
Manages a pool of available Items. It handles shop ”refreshes” and processes the exchange of player money.

### RandomNumGenerator
A utility class that is seeded and generates a random number to support any other classes.

### Events
Monitors game state to trigger events or special encounters both ran-
domly and at predetermined debt milestones.

### SoundHandler
An interface between the game and audio files. It triggers the
sound effects when specific actions (spin, win, buy, etc.) occur.