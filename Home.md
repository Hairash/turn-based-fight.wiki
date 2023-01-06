Welcome to the turn-based-fight wiki!

# Game
* status: GameStatus
* players: list[Player]
* cur_player: int
* turn: int

# GameStatus
- new
- started
- finished

# Player
* units: list[Unit]
* actions: list[PlayerAction]
* cur_action

# Unit
* cur_action: ActionTaken
* hp: int
* damage: int
* range: int
* actions: list[UnitAction]

# ActionTaken
* action: UnitAction | PlayerAction
* parameters: dict[str: ...]


