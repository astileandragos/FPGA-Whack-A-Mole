# FPGA Whack-a-Mole Game

A hardware implementation of the classic Whack-a-Mole game on the Digilent Nexys 4 FPGA board. This project focuses on state-machine-based game logic, pseudo-random target generation, and real-time hardware interaction.

## Gameplay Demo

**1. Gameplay & Scoring**  
The game generates random LED targets. A successful hit triggers a blinking animation and increments the player's score.  
![Scoring and Blink Demo](pointsblink_whack-a-mole.gif)

**2. Game Over State**  
The game counts wrong-switch mistakes. After 3 mistakes, the game enters the "game over" state and displays the final score.  
![Game Over Demo](lose-whack-a-mole.gif)

## Tech Stack
- **Language:** VHDL
- **Hardware:** Digilent Nexys 4 (Artix-7)
- **Tools:** Xilinx Vivado

## How to Play
| Input | Function |
|---|---|
| `SW0`–`SW15` | Each switch is the "hammer" for the LED directly above it |
| `BTNC` | Reset the game |

1. A random LED lights up (the "mole").
2. Flip the switch under it **up**, then back **down**, to score a hit. The score is shown on the 7-segment display.
3. Flipping any **other** switch counts as a mistake.
4. Every 10 hits, the LEDs and the display blink as a reward.
5. After **3 mistakes** the game is over: all LEDs light up, and the display shows the final score next to the word `LOSE`.

## Key Features & Architecture
- **Game Logic (FSM):** The core gameplay loop, state transitions, and mistake tracking are managed by a Finite State Machine.
- **Randomization (LFSR):** Uses a Linear-Feedback Shift Register to unpredictably generate the next LED target.
- **Input Handling:** All 16 switches pass through a two-flip-flop synchronizer and a 10 ms debouncer (16 instances created with a VHDL `generate` loop).
- **Custom 7-Segment Driver:** Multiplexes 8 digits and includes custom glyphs, used to spell `LOSE` on the game-over screen.

### FSM State Diagram
The logic flow detailing the transitions between idle, target generation, waiting for input, and game over states:  
![FSM Diagram](block_diagram_fsm_whack-a-mole.png)

### Project Structure
| File | Description |
|---|---|
| `fsm.vhd` | Top-level entity: game FSM, LFSR, scoring and mistake tracking |
| `debouncing.vhd` | Switch synchronizer and debouncer |
| `driver7seg.vhd` | 8-digit 7-segment multiplexing driver |
| `Nexys-4-Master.xdc` | Pin and clock constraints for the Nexys 4 |

## How to Run
1. Open a new RTL project in Xilinx Vivado.
2. Import the VHDL source files and the `Nexys-4-Master.xdc` constraint file.
3. Set `fsm.vhd` as the Top Module.
4. Run Synthesis, Implementation, and Generate Bitstream.
5. Program the FPGA board and start playing!
