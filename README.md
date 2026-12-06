# Pong Final-Project

**Author:** Ahmir Haywood  
**Year:** 2026  
**Framework:** LÖVE (Love2D) / Lua  
**Video Walkthrough:** https://youtu.be/gswU9UqzPRw

## Overview

A custom remake of the classic Pong game. It is built in Lua with the LÖVE2D framework. It features the basics such as paddle/ball physics, scoring, and retro virtual resolution scaling. Also included in this version are selectable game modes (AI and Multiplayer), three adjustable AI difficulty presets (Easy, Medium, Hard) via tuned speed and deadzone values, as well as colour-coded HUD labels, and distinctive paddle colours (light red for Player 1, and light blue for Player 2).

## Controls

- **Start Screen:**
  - `Enter` / `Return`: Begin match (enters serve phase)
  - `M`: Toggle between AI and Multiplayer (2P)
  - `1`, `2`, `3`: Choose your AI difficulty (1 = Easy, 2 = Medium, 3 = Hard)
- **Gameplay:**
  - `W` / `S`: Move Player 1 paddle
  - `I` / `K`: Controls Player 2 paddle (when 2P enabled)
  - `Enter` / `Return`: Serve the ball / restart after the match is over
  - `Esc`: Quit

## Challenges, What I Learned & What I Enjoyed

- **Debugging & Syntax/Scope Fixes:** Tracking down mismatched end blocks, function ordering/scope issues, and HUD spacing/color state details taught me to read error messages closely and verify control flow and rendering order step by step.
- **Tuning AI Difficulty:** Changing paddle speed and deadzone parameters across Easy, Medium, and Hard illustrated how slight adjustments in parameters can make a significant difference in how a player perceives an opponent as either "fair" or "aggressive".
- **What I Enjoyed:** Adding quality-of-life touches like instant mode/difficulty switching, color-coded labels, and light red vs. light blue paddles made the project feel much more complete and fun to playtest. It made the project feel a lot more finished and enjoyable to playtest.
