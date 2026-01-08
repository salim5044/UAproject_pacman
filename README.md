# 🎮 Pac-Man Project - Advanced Programming

[![CircleCI](https://dl.circleci.com/status-badge/img/gh/salim5044/Pacman_UAproject/tree/main.svg?style=svg)](https://dl.circleci.com/status-badge/redirect/gh/salim5044/Pacman_UAproject/tree/main)

A modern C++ implementation of the classic Pac-Man game using SFML, featuring advanced design patterns and clean architecture.

---

## 👤 Student Information

**Name:** Salim Tahiri
**Student Number:** s043857
**Course:** Advanced Programming  
**Academic Year:** 2025-2026  
**Institution:** University of Antwerp

---

## 📹 Project Video

🎥 **Demo & Design Discussion:**  https://youtu.be/cBIAFetcQ2U

*(10-minute video covering gameplay demonstration and architectural design choices)*

---

## 🎯 Project Overview

This project is a fully-featured Pac-Man clone developed as part of the Advanced Programming course. The implementation demonstrates:

- ✅ Complete separation between game logic and graphical representation
- ✅ Implementation of 5 core design patterns (MVC, Observer, Abstract Factory, State, Singleton)
- ✅ Four distinct ghost AI behaviors (Chase, Ambush, Random, Locked Direction)
- ✅ Multi-level progression with increasing difficulty
- ✅ Frame-rate independent gameplay
- ✅ Complete CI/CD pipeline with CircleCI

---

## 🏗️ Architecture

### Design Patterns Implemented

1. **Model-View-Controller (MVC)**
   - Model: Entity classes (game logic)
   - View: EntityView classes (SFML rendering)
   - Controller: World class (game orchestration)

2. **Observer Pattern**
   - Views observe Entities for rendering updates
   - Score system observes Entities for game events

3. **Abstract Factory**
   - Logic library defines abstract interface
   - Representation implements concrete factory with SFML

4. **State Pattern**
   - State stack for menu/play/pause/gameover transitions
   - Each state manages its own lifecycle

5. **Singleton Pattern**
   - Stopwatch: frame-independent timing
   - Random: centralized random number generation

### Project Structure
```
Pacman_UAproject/
├── .circleci/
│   └── config.yml              # CI/CD configuration
├── Pacman_Project/
│   ├── logic/                  # Game logic (no SFML dependencies)
│   │   ├── CMakeLists.txt
│   │   ├── Entity.cpp/.h
│   │   ├── Ghost.cpp/.h
│   │   ├── World.cpp/.h
│   │   ├── Score.cpp/.h
│   │   ├── Stopwatch.cpp/.h
│   │   ├── Random.cpp/.h
│   │   └── Config.cpp/.h
│   └── representation/         # SFML rendering
│       ├── CMakeLists.txt
│       ├── main.cpp
│       ├── Game.cpp/.h
│       ├── ConcreteFactory.cpp/.h
│       ├── EntityView.h
│       ├── PacmanEntityView.h
│       ├── GhostEntityView.h
│       ├── SimpleEntityView.h
│       ├── Menustate.cpp/.h
│       ├── Playstate.cpp/.h
│       ├── PausedState.cpp/.h
│       ├── Gameoverstate.cpp/.h
│       ├── Victorystate.cpp/.h
│       ├── Camera.h
│       ├── StateManager.h
│       └── assets/
│           ├── sprites.png
│           ├── DejaVuSans.ttf
│           └── map.txt
├── CMakeLists.txt              # Root build configuration
└── README.md
```

---

## 🎮 Features

### Core Gameplay
- ✅ Classic Pac-Man maze navigation
- ✅ Coin collection with time-based scoring bonus
- ✅ Power pellets triggering fear mode
- ✅ Four ghosts with unique AI behaviors
- ✅ Three lives system
- ✅ Multi-level progression (3 levels)
- ✅ High score persistence

### Ghost AI
1. **Ghost R (Red)** - Locked Direction AI
   - Locks to a direction, 50% chance to reconsider at intersections
   
2. **Ghost I (Pink)** - Ambush AI
   - Targets 4 tiles ahead of Pac-Man's current direction
   
3. **Ghost B (Blue)** - Ambush AI
   - Same as Ghost I, delayed spawn (5s) and chase (5s)
   
4. **Ghost A (Orange)** - Chase AI
   - Directly chases Pac-Man by minimizing Manhattan distance
   - Delayed spawn (10s) and chase (10s)

### Technical Features
- Frame-rate independent movement using deltaTime
- Normalized coordinate system [-1, 1] for resolution independence
- Smooth grid-aligned turning mechanics
- Ghost house exit pathfinding
- Dynamic difficulty scaling per level
- Custom collision detection (no SFML utilities)

---

## 🛠️ Dependencies

### Required
- **CMake** 3.16 or higher
- **C++ Compiler** with C++20 support (GCC 13.2.0+ or Clang 18.0.0+)
- **SFML** 2.6.1 (System, Window, Graphics modules)

### Reference Platform
- **OS:** Ubuntu 24.04.3 LTS
- **CMake:** 3.28.3
- **GCC:** 13.2.0
- **SFML:** 2.6.1

---

## 🚀 Building the Project

### Ubuntu/Linux
```bash
# Install dependencies
sudo apt-get update
sudo apt-get install cmake g++ libsfml-dev

# Clone repository
git clone https://github.com/salim5044/Pacman_UAproject.git
cd Pacman_UAproject

# Build
mkdir build
cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
cmake --build .

# Run
./Pacman_Project/representation/PacmanSFML
```

### Windows (MinGW)
```bash
# Ensure SFML is installed (see SFML website for Windows installation)

# Build
mkdir build
cd build
cmake .. -G "MinGW Makefiles" -DCMAKE_BUILD_TYPE=Release
cmake --build .

# Run
Pacman_Project\representation\PacmanSFML.exe
```

---

## 🎯 How to Play

### Controls
- **Arrow Keys** - Move Pac-Man (Up, Down, Left, Right)
- **ESC** - Pause game
- **SPACE** - Return to menu (from pause/game over)
- **M** - Return to menu (from pause)
- **Mouse** - Click "PLAY" button in menu

### Objective
- Collect all coins and fruits to advance to the next level
- Avoid ghosts (unless in fear mode)
- Eat fruits to trigger fear mode and consume ghosts for bonus points
- Survive 3 levels to win the game

### Scoring
- **Coin:** 10 points (+ time bonus)
- **Power Pellet:** 50 points
- **Fruit:** 100 points (+ activates fear mode)
- **Ghost:** 200 points (during fear mode)
- **Level Clear:** 500 points bonus
- **Score Decay:** -1 point per second when not collecting coins

---

## 🔧 Configuration

Game constants can be modified in `Config.h`:
```cpp
const float BASE_SPEED = 0.35f;                    // Entity movement speed
const float GHOST_SPEED_INCREMENT = 0.06f;         // Speed increase per level
const float FEAR_DURATION_BASE = 8.0f;             // Fear mode duration (level 1)
const float FEAR_DURATION_DECREMENT = 1.0f;        // Duration decrease per level
const float FEAR_SPEED_MULTIPLIER = 0.5f;          // Ghost speed during fear mode

const int COIN_SCORE = 10;                         // Points per coin
const int POWER_PELLET_SCORE = 50;                 // Points per power pellet
const int FRUIT_SCORE = 100;                       // Points per fruit
const int GHOST_SCORE = 200;                       // Points per ghost
const int LEVEL_CLEAR_BONUS = 500;                 // Bonus for clearing level
```

---

## 🧪 Testing

### Local Testing
```bash
cd build
ctest --output-on-failure
```

### CI/CD
The project uses CircleCI for continuous integration:
- Automatic builds on every commit
- Tests on Ubuntu 24.04 (reference platform)
- Build status visible on GitHub commits

View build status: [CircleCI Dashboard](https://app.circleci.com/pipelines/github/salim5044/Pacman_UAproject)

---

## 📚 Code Quality

### Design Principles
- **SOLID principles** throughout the codebase
- **Low coupling** between logic and representation
- **High cohesion** within individual classes
- **Smart pointers** (shared_ptr, weak_ptr) for memory management
- **No raw pointers** except where design patterns require

### Code Standards
- C++20 standard
- Exception handling for file operations
- Proper use of const, override, static keywords
- Virtual destructors for polymorphic classes
- No memory leaks (verified with valgrind)

---

## 🎓 Academic Context

This project demonstrates proficiency in:
- Advanced C++ programming techniques
- Object-oriented design patterns
- Game development architecture
- CMake build systems
- Continuous integration practices
- Graphics programming with SFML

Developed as the final project for the Advanced Programming course at the University of Antwerp.

---

## 📄 License

This project is submitted as academic work for the Advanced Programming course.  
© 2025 [JOUW NAAM] - University of Antwerp

---

## 🙏 Acknowledgments

- **SFML Library** - For the graphics framework
- **Prof. Guillermo Pérez** - Course instructor
- **Original Pac-Man** - Namco (1980)

---

## 📧 Contact

For questions or issues regarding this project:

**Email:** salim.tahiri@student.uantwerpen.be  
**GitHub:** [salim5044](https://github.com/salim5044)

---

## 📊 Project Statistics

- **Lines of Code:** ~3000+ (excluding comments)
- **Classes:** 25+
- **Design Patterns:** 5
- **Build Time:** ~50 seconds (CI)
- **Development Time:** [AANTAL WEKEN] weeks

---

*Last Updated: January 2026*
