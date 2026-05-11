# Tank Game Specification

## Project Overview
- **Project Name**: Tank Game (坦克大战)
- **Type**: 2D Top-Down Tank Battle Game
- **Core Functionality**: Player controls a tank to battle enemy tanks, destroy them all to win
- **Target Users**: Casual gamers looking for retro arcade experience

## Visual Specification

### Scene Setup
- **View**: Top-down 2D perspective
- **Canvas Size**: 800x600 pixels, centered
- **Background**: Dark military green (#1a1a2e) with subtle grid pattern

### Art Style
- **Theme**: Retro 8-bit military style
- **Color Palette**:
  - Player tank: Military green (#4a7c59) with orange accent (#e07a5f)
  - Enemy tanks: Dark red (#8b2635) with gray accent (#4a4a4a)
  - Bullets: Bright yellow (#f4d35e)
  - Walls/Bricks: Brown (#8b4513) with texture
  - UI: Cream white (#f5f5dc)

### Visual Elements
- **Player Tank**: Rectangle with turret, rotates smoothly
- **Enemy Tanks**: Similar shape, different color scheme
- **Bullets**: Small circles with glow effect
- **Explosions**: Particle-based animation with orange/red colors
- **Walls**: Brick pattern using canvas rectangles
- **Map**: Pre-designed level with walls forming maze-like structure

## Game Mechanics

### Player Controls
- **W/↑**: Move forward
- **S/↓**: Move backward
- **A/←**: Rotate left
- **D/→**: Rotate right
- **Space**: Fire bullet

### Player Tank
- Movement speed: 3 pixels/frame
- Rotation speed: 5 degrees/frame
- Fire rate: 1 bullet per 300ms (cooldown)
- Health: 3 hits

### Enemy Tanks
- 5 enemy tanks per level
- Simple AI: move in random directions, shoot when player is in line of sight
- Movement speed: 1.5 pixels/frame
- Fire rate: 1 bullet per 1500ms

### Bullets
- Speed: 6 pixels/frame
- Damage: 1 hit
- Destroyed on collision with wall or tank

### Win/Lose Conditions
- **Win**: All enemy tanks destroyed
- **Lose**: Player health reaches 0
- Lives: 3 lives per game

### Scoring
- Enemy tank destroyed: +100 points
- Bonus life every 1000 points

## UI Elements

### HUD (Heads-Up Display)
- Top-left: Score display
- Top-right: Lives remaining
- Top-center: Level indicator

### Game States
- **Start Screen**: Title, "Press ENTER to Start" prompt
- **Playing**: Active gameplay
- **Game Over**: "Game Over" message, final score, restart prompt
- **Victory**: "Level Complete" message, next level prompt

## Technical Specification

### Implementation
- Pure HTML5 Canvas + Vanilla JavaScript
- Single HTML file (index.html)
- RequestAnimationFrame for game loop
- Object-oriented design for tanks and bullets

### Collision Detection
- Rectangle-based AABB collision for tanks and walls
- Circle collision for bullets

## Acceptance Criteria

1. Player tank moves smoothly with WASD/Arrow keys
2. Player tank rotates independently of movement direction
3. Bullets fire from tank turret in facing direction
4. Enemy tanks move and shoot at player
5. Collision detection works for walls, tanks, and bullets
6. Score increments when enemies destroyed
7. Game over triggers when player loses all lives
8. Victory triggers when all enemies destroyed
9. Game can be restarted after game over
10. Visual feedback: explosions, damage indication
