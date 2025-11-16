# TASKMASTER: Python to Go Conversion

## Project Overview
Convert the CLI card game (pymonsters.py) from Python to Go while maintaining all functionality.

## Game Architecture Analysis

### Core Components
1. **Mon struct** - Monster cards with attributes (name, atk, hp, maxhp, cost, radius, pos, isEmpty)
2. **Player struct** - Player state (name, elx/elixir, deck, hand, board, endt)
3. **Game Flow** - Turn-based combat with deck management, card playing, and attacking
4. **UI** - Terminal-based display with ASCII card representations

---

## Conversion Task List

### Phase 1: Project Setup & Structure
- [ ] **Task 1.1**: Initialize Go module with `go mod init cli_card_game`
- [ ] **Task 1.2**: Create basic project structure:
  - `main.go` - Entry point and game loop
  - `monster.go` - Monster struct and factory functions
  - `player.go` - Player struct and methods
  - `game.go` - Game logic (battle, win conditions)
  - `ui.go` - Display functions (printBoard, printHand)
  - `deck.go` - Deck management and predefined decks

### Phase 2: Data Structures
- [ ] **Task 2.1**: Define `Monster` struct with fields:
  - Name, Atk, MaxHP, HP, Cost, Radius, Pos, IsEmpty
- [ ] **Task 2.2**: Define `Player` struct with fields:
  - Name, Elx (elixir), Deck ([]string), Hand ([]*Monster), Board ([]*Monster), EndTurn (bool)
- [ ] **Task 2.3**: Create monster factory functions:
  - NewAlpaca(), NewBlobus(), NewGoblin(), NewKnight(), NewShrimp(), NewSpider(), NewTree(), NewWolfie()
- [ ] **Task 2.4**: Create monster factory map (map[string]func() *Monster)

### Phase 3: Player Methods
- [ ] **Task 3.1**: Implement `Draw()` method - draw cards from deck to hand (max 3)
- [ ] **Task 3.2**: Implement `PlayMonster()` method - play card from hand to board
  - Check elixir cost
  - Check board slots (max 3)
  - Update positions
- [ ] **Task 3.3**: Implement `Attack()` method - attack opponent's board
  - Handle parallel attacks
  - Handle mismatched board sizes
  - Update HP and handle deaths
  - Award elixir for kills
- [ ] **Task 3.4**: Implement `Turn()` method - main turn loop
  - Draw cards
  - Add elixir (+3 per turn)
  - Display board and hand
  - Handle user input
  - Execute attacks

### Phase 4: UI Functions
- [ ] **Task 4.1**: Implement `Clear()` function - cross-platform terminal clear
  - Windows: exec.Command("cmd", "/c", "cls")
  - Unix: exec.Command("clear")
- [ ] **Task 4.2**: Implement `PrintHand()` method - ASCII card display
  - Card borders
  - Name, Cost, Atk, HP display
  - Position numbers
  - Deck count and elixir display
- [ ] **Task 4.3**: Implement `PrintBoard()` function - display both player boards
  - Opponent info (name, elixir, hand/deck counts)
  - Opponent board (name, atk, hp)
  - Player board (name, atk, hp)
- [ ] **Task 4.4**: Implement `DeckPrint()` function - visual deck display for selection
  - Split into rows of 4 cards
  - Show all card stats

### Phase 5: Deck Management
- [ ] **Task 5.1**: Define predefined decks (deck1, deck2, deck3, deck4)
  - deck1: Knight, Wolfie, Goblin, Blobus×2, Shrimp×2, Knight
  - deck2: Goblin, Blobus, Goblin, Blobus, Alpaca, Knight, Spider×2
  - deck3: Knight, Wolfie, Goblin, Spider, Blobus, Shrimp, A Tree, Alpaca
  - deck4: Goblin, Blobus, Wolfie, Blobus, Wolfie, Shrimp, Spider×2
- [ ] **Task 5.2**: Implement `DeckPick()` function - interactive deck selection
  - Display all decks
  - Show visual preview
  - Confirm selection
  - Assign to player

### Phase 6: Game Logic
- [ ] **Task 6.1**: Implement `WinCheck()` function
  - Check if player has no cards in deck, hand, and board
  - Return winner
- [ ] **Task 6.2**: Implement `Battle()` function - main game loop
  - Alternate turns between players
  - Check win condition after each turn
- [ ] **Task 6.3**: Implement `IsDead()` method for Monster
  - Return true if HP <= 0

### Phase 7: Main Game Flow
- [ ] **Task 7.1**: Initialize players (Player1 and Player2)
- [ ] **Task 7.2**: Get player names from input
- [ ] **Task 7.3**: Player 1 deck selection
- [ ] **Task 7.4**: Player 2 deck selection
- [ ] **Task 7.5**: Display arena entry messages
- [ ] **Task 7.6**: Start battle loop

### Phase 8: Input Handling & Validation
- [ ] **Task 8.1**: Implement input reader with `bufio.Scanner`
- [ ] **Task 8.2**: Validate card selection input (0 to end turn, 1-3 for cards)
- [ ] **Task 8.3**: Validate deck selection input (1-4)
- [ ] **Task 8.4**: Handle Y/N confirmations for deck selection

### Phase 9: Testing & Debugging
- [ ] **Task 9.1**: Test monster creation and stats
- [ ] **Task 9.2**: Test player draw mechanics
- [ ] **Task 9.3**: Test card playing (elixir cost, board limits)
- [ ] **Task 9.4**: Test attack mechanics (damage, kills, elixir awards)
- [ ] **Task 9.5**: Test win conditions
- [ ] **Task 9.6**: Test full game flow (2-player game from start to finish)
- [ ] **Task 9.7**: Test edge cases:
  - Playing with insufficient elixir
  - Playing with full board
  - Attacking with mismatched board sizes
  - Running out of cards

### Phase 10: Polish & Documentation
- [ ] **Task 10.1**: Add code comments and documentation
- [ ] **Task 10.2**: Create README_GO.md with:
  - Build instructions (`go build`)
  - Run instructions (`./cli_card_game` or `go run .`)
  - Game rules and mechanics
- [ ] **Task 10.3**: Format code with `go fmt`
- [ ] **Task 10.4**: Run `go vet` for static analysis
- [ ] **Task 10.5**: Add go.mod and go.sum files

### Phase 11: Optional Enhancements
- [ ] **Task 11.1**: Add unit tests for core functionality
- [ ] **Task 11.2**: Improve error handling with custom error types
- [ ] **Task 11.3**: Add logging for debugging
- [ ] **Task 11.4**: Consider adding color output with a library like fatih/color
- [ ] **Task 11.5**: Add save/load game state functionality

---

## Key Differences: Python → Go

| Aspect | Python | Go |
|--------|--------|-----|
| **Classes** | `class Player:` | `type Player struct` |
| **Methods** | `def turn(self, o):` | `func (p *Player) Turn(o *Player)` |
| **Lists** | `[]` dynamic | `[]Monster` slices |
| **Dictionaries** | `dict{}` | `map[string]func()` |
| **String concat** | `+` or f-strings | `+` or `fmt.Sprintf()` |
| **Input** | `input()` | `bufio.Scanner` or `fmt.Scan()` |
| **Clear screen** | `os.system()` | `exec.Command()` |
| **None/nil** | `None` | `nil` |
| **Error handling** | Try/except | Error returns |

---

## Estimated Complexity
- **Total Tasks**: 50+
- **Estimated Time**: 6-10 hours for experienced Go developer
- **Difficulty**: Intermediate
- **Main Challenges**:
  1. Terminal clearing cross-platform
  2. String formatting for ASCII cards
  3. Slice manipulation for deck/hand/board
  4. User input handling and validation

---

## Progress Tracking
- **Phase 1**: ⬜ Not Started
- **Phase 2**: ⬜ Not Started
- **Phase 3**: ⬜ Not Started
- **Phase 4**: ⬜ Not Started
- **Phase 5**: ⬜ Not Started
- **Phase 6**: ⬜ Not Started
- **Phase 7**: ⬜ Not Started
- **Phase 8**: ⬜ Not Started
- **Phase 9**: ⬜ Not Started
- **Phase 10**: ⬜ Not Started
- **Phase 11**: ⬜ Not Started (Optional)

---

## Notes
- Python version is fully functional - use as reference
- Lua version has bugs - ignore for conversion
- Go version should maintain identical game mechanics
- Focus on idiomatic Go code (pointer receivers, error handling, etc.)
