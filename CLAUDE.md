# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a collection of standalone HTML5 games, each implemented as a single self-contained file with embedded CSS and JavaScript. The repository contains:

- `ball_catcher_game.html` - Arcade-style ball catching game with glassmorphism UI
- `chess3d.html` - Full-featured chess game with 3D visual effects and animations  
- `macos_space_shooter.html` - Space shooter game with macOS-inspired design aesthetic
- `space_shooter_architecture.html` - Interactive architecture diagram explaining the space shooter implementation

## Architecture Pattern

All games follow a consistent single-file architecture:

### Structure
- **HTML**: Semantic markup with game containers and UI elements
- **CSS**: Embedded styling with extensive use of gradients, transforms, and keyframe animations
- **JavaScript**: Object-oriented game logic with ES6+ class-based design

### Common Patterns
- **Game Loop**: `requestAnimationFrame()` based rendering loop at 60fps
- **Entity Management**: Arrays to track game objects (bullets, enemies, power-ups)
- **Collision Detection**: AABB (Axis-Aligned Bounding Box) rectangle collision
- **DOM-Based Rendering**: HTML elements positioned with CSS transforms instead of Canvas
- **Hardware Acceleration**: CSS animations and transforms leverage GPU for performance
- **Event-Driven Input**: Keyboard event listeners with state management objects

### Visual Design Philosophy
- **Modern UI**: Glassmorphism effects with `backdrop-filter: blur()`
- **Gradient Backgrounds**: Multi-layer radial and linear gradients for depth
- **Smooth Animations**: CSS keyframes with easing functions for fluid motion
- **Responsive Design**: Viewport-relative units and resize handling

## Development Commands

Since these are static HTML files, no build process is required:

```bash
# Open any game in the default browser
xdg-open filename.html

# For development, use a local server to avoid CORS issues
python -m http.server 8000
# Then open http://localhost:8000/filename.html
```

## Code Conventions

### CSS
- Use CSS custom properties for dynamic values (`--dx`, `--dy` for particle effects)
- Leverage `transform3d()` and `translateZ()` for hardware acceleration
- Implement animations with `@keyframes` rather than JavaScript tweening
- Use `backdrop-filter` and `rgba()` colors for glassmorphism effects

### JavaScript
- Single class per game encapsulating all logic
- Use `getBoundingClientRect()` for collision detection
- Manage entity lifecycle with arrays and `setTimeout` cleanup
- Handle input with key state objects updated on keydown/keyup events

### Game Design Patterns
- **Progressive Difficulty**: Wave systems that increase spawn rates and enemy health
- **Visual Feedback**: Particle effects, screen shake, and color changes for game events  
- **UI Polish**: Smooth transitions between game states and responsive HUD elements

## File Organization

Each game is completely self-contained with no external dependencies. Games can be:
- Opened directly in any modern browser
- Hosted on any static web server
- Embedded in other web applications
- Modified independently without affecting other games

The architecture documentation (`space_shooter_architecture.html`) serves as a visual reference for understanding the technical implementation patterns used across all games.