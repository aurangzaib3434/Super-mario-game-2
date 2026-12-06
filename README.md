# Super Mario Engine — EL2003 COAL Semester Project

A classic 16-bit Real-Mode side-scrolling platformer built completely from scratch in pure x86 Assembly language (`NASM`) for `DOSBox`, without any external graphics libraries or game engines.

* **Course:** EL2003 — Computer Organization and Assembly Language (Fall 2026)

* **Campus:** FAST-NUCES, Chiniot-Faisalabad Campus

* **Section:** BSE-3A

* **Lab Instructor:** Muhammad Talha Dar

## Team Members & Module Distribution

| Name | Roll Number | Modules Assigned | Responsibilities | 
| ----- | ----- | ----- | ----- | 
| **Aurang Zaib** | `25F-6535` | Modules 1 – 5 | `.COM` Skeleton & Constants, VGA Mode 13h Primitives, 60x12 Level Map & Tile Jump Table, Original Sprites (Mirroring & Clipping), 64 KB Off-Screen Frame Buffer | detect hurdles
| **Haris Altaf** | `25F-3010` | Modules 6 – 10 | One-Way Scrolling Camera, Custom `INT 09h` Keyboard ISR, `INT 1Ch` Timer Chaining & Game Clock, 8.8 Fixed-Point Physics, Axis-Separated Collision Detection | 
| **Zohaib Hassan** | `25F-6044` | Modules 11 – 15 | Goomba & Koopa Troopa AI + Shell Physics, `?` Blocks / Bricks / Mushroom Power-Up, 32-Bit Score & HUD, Jump-Table State Machine, Win / Death / Clean Exit | 

## Repository Structure

```
COAL_Project_BSE_3A_25F-6535_25F-3010_25F-6044/
├── mario.asm            # Complete commented 16-bit x86 NASM source code
├── mario.com            # Pre-compiled 16-bit DOS executable
└── README.md            # Project documentation, build steps & controls

```

## Build & Run Instructions (DOSBox)

1. Open **DOSBox (v0.74-3 or later)** and mount your project directory:

   ```
   mount c C:\path\to\COAL_Project_BSE_3A_25F-6535_25F-3010_25F-6044
   c:
   
   ```

2. Assemble `mario.asm` into `mario.com` using NASM:

   ```
   nasm mario.asm -o mario.com
   
   ```

3. Run the game:

   ```
   mario.com
   
   ```

*(Note: Frame pacing is synchronized directly to the hardware timer interrupt `INT 1Ch` via `WaitNextTick`, ensuring consistent speed across different DOSBox cycle settings.)*

## Controls

| Key | Scan Code | Action | 
| ----- | ----- | ----- | 
| **Left / Right Arrow** | `4Bh` / `4Dh` | Walk left or right (camera scrolls right past `x = 160`, never scrolls left) | 
| **Left / Right Shift** | `2Ah` / `36h` | Hold while moving to run at sprint speed | 
| **Space Bar** | `39h` | Jump from solid ground (tap = low hop, hold = full jump / higher stomp bounce) | 
| **Up / Down Arrow** | `48h` / `50h` | Navigate selection highlight on the Title screen | 
| **Enter** | `1Ch` | Select menu option or continue from Level Complete / Game Over screens | 
| **P** | `19h` | Pause or resume gameplay (freezes clock, Mario, and enemies) | 
| **Esc** | `01h` | Return to Title screen from Gameplay/Pause; clean exit to DOS from Title | 

## Memory Architecture

* **Program Model:** Single-segment `.COM` executable (`ORG 100h`) sharing one 64 KB segment for code, data, and stack.

* **Off-Screen Frame Buffer:** Because a full VGA Mode 13h (`320x200`, 256-color) buffer requires `64,000` bytes and cannot fit inside the `.COM` segment alongside code and data, `start` shrinks the initial `.COM` memory block to 64 KB (`INT 21h, AH=4Ah`) and allocates an independent 64 KB segment (`INT 21h, AH=48h`) stored in `[fb_seg]` (with a `CS + 1000h` fallback).

* **Zero-Flicker Rendering:** Each frame clears `[fb_seg]` with `REP STOSW` (`32,000` words), draws all layers into the off-screen segment, and transfers the completed frame to VGA video memory (`0A000h`) in a single block move (`REP MOVSW`). On exit, the allocated segment is released via `INT 21h, AH=49h`.

## Game State Machine

The main loop dispatches execution through `state_jump_table` indexed by `[game_state]`:

* **`STATE_TITLE` (0):** Displays the title banner, `START GAME` / `EXIT` menu, and team footer.

* **`STATE_PLAYING` (1):** Runs the 10-step per-frame pipeline (input, physics, enemies, items, collisions, 1-second clock, death/win checks, camera update, buffer render, VGA blit).

* **`STATE_PAUSED` (2):** Freezes all entity movement and the countdown timer while displaying the `PAUSED` overlay.

* **`STATE_DYING` (3):** Plays Mario's death hop (skipped on pit falls) and gravity fall off-screen before decrementing lives.

* **`STATE_LIFELOST` (4):** Displays `WORLD 1-1` and remaining lives for \~2 seconds before calling `ResetLevel`.

* **`STATE_WINSEQ` (5):** Awards flagpole height points (`100` to `5000`), slides Mario down the pole, walks him toward the castle, and adds `time_left * 50` bonus points.

* **`STATE_COMPLETE` (6):** Displays coins, time bonus, and final score until `Enter` returns to the Title screen.

* **`STATE_GAMEOVER` (7):** Displays `GAME OVER` and final score when lives reach `0`.

* **`STATE_EXIT` (8):** Restores original `INT 09h` and `INT 1Ch` vectors, switches back to `80x25` text mode (`03h`), frees buffer memory, and exits to DOS (`INT 21h, AH=4Ch`).

## Deviations, Debug Keys & Known Limitations

* **Deviations from Manual:** None — all scoring tables, stomp chains, health rules (`HP = 1` Small, `HP = 2` Super), 2-second blinking invulnerability, 8-frame shell kick grace period, and physics match Section 5 and Appendix A.

* **Debug Keys:** None included in the release build.

* **Known Limitations:**

  1. Single-level campaign (`World 1-1`, `60x12` tiles) compiled statically into the `.COM` binary.

  2. No PC Speaker sound effects or persistent disk-saved high score file across DOSBox restarts.
