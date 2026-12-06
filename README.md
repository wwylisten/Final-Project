# Pong Final-Project

**Author:** Ahmir Haywood  
**Year:** 2026  
**Framework:** LÖVE (Love2D) / Lua  
**Video Walkthrough:** [https://youtu.be/gswU9UqzPRw]

## Overview
A customized remake of classic Pong built in Lua with the LÖVE2D framework. In addition to core paddle/ball physics, scoring, and retro virtual resolution scaling, this build adds selectable game modes (**AI** and **Multiplayer**), three distinct AI difficulty presets (**Easy**, **Medium**, **Hard**) with tuned speed and deadzone values, color-coded HUD labels, and distinct paddle colors (light red for Player 1 and light blue for Player 2).

## Controls
- **Start Screen:**
  - `Enter` / `Return`: Start match (enters serve phase)
  - `M`: Toggle between AI and Multiplayer (`2P`)
  - `1`, `2`, `3`: Select AI difficulty (**1** = Easy, **2** = Medium, **3** = Hard)
- **Gameplay:**
  - `W` / `S`: Move Player 1 paddle
  - `I` / `K`: Move Player 2 paddle (in 2P mode)
  - `Enter` / `Return`: Serve ball / restart after a match ends
  - `Esc`: Quit
