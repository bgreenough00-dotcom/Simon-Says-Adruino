# Simon-Says Arduino Project

**Group members:** Stefan Catoiu, George Owens, Dexter White, and Brandon Greenough 

## Project Overview 

This is an Arduino-recreated version of the game Simon Says. The game generates a sequence of randomized patterns using a red and green LED. Each level increments this sequence by one. The goal of the game is to repeat as many sequences of randomized light patterns using the buttons in front of the LEDs without taking too long to press a button or pressing the wrong button in the sequence. A piezo speaker is used to play a beginning tune, a tune for each light and button, and an error tune.

## Components 

- 1 × Arduino Uno 
- 1 × Breadboard
- 1 × Red LED
- 1 × Green LED
- 1 × Piezo Speaker
- 9 × Jumper cables
- 3 × 220 Ω resistors

## Tinkercad Diagram

![image alt](https://github.com/bgreenough00-dotcom/Simon-Says-Adruino/blob/df980211a82219cd1ff6dd326536d12b09e94f53/59c16a27-b0c8-4e94-b9e6-360a78d9d1fb.png)

## Arduino Diagram

<img width="3021" height="2206" alt="IMG_2524" src="https://github.com/user-attachments/assets/1650e3f0-ffeb-4f1b-9e09-534365905852" />

## Tinkercad Simulation

https://github.com/user-attachments/assets/b615b8e2-1eb7-4265-9d1a-e599676fc18d

Tinkercad link: https://www.tinkercad.com/things/98lzRr2z7mM-arduino-project?sharecode=tcAqVPZjjTtErCXk7N5reEm_MgZN6Uk8ZFTy7UkMO4k

## How to Play

1. The game starts automatically when you run the Tinkercad simulation or upload the sketch to the Arduino Uno.
   
2. An intro melody plays (660 ms), followed by a 500 ms pause.

3. The game plays a sequence of lights and tones, starting with one step on Level 1 (250 ms on, 250 ms off per step). Each light has its own color and tone (880 Hz for left, 440 Hz for right).

4. The game plays a sequence of lights and tones, starting with one step on Level 1 (250 ms on, 250 ms off per step). Each light has its own color and tone (880 Hz for left, 440 Hz for right).

5. Once the sequence finishes, press the matching buttons in the exact same order. You have up to 3000 ms (3 seconds) to make each button press.

6. If you enter the full sequence correctly, the game pauses for 500 ms, adds one new random step to the end of the sequence, and repeats Steps 3 and 4 (up to 100 levels).

7. The game ends immediately and plays an error sound (550 ms) followed by an ending melody (950 ms) if:

    - You press the wrong button.

    - You take longer than 3000 ms (3 seconds) to press a button.

8. After a 1500 ms (1.5-second) pause, the game resets to Level 1, plays the intro tune again, and generates a brand-new sequence.


## Sample Serial Monitor Output

```text
Game starting...

Level 1
LED sequence: L
You pressed: L
Correct! Move to next level!

Level 2
LED sequence: LL
You pressed: LL
Correct! Move to next level!

Level 3
LED sequence: LLR
You pressed: LLR
Correct! Move to next level!

Level 4
LED sequence: LLRR
You pressed: R
Incorrect button!
Wrong or timeout! Game Over!

Game restarting...

Level 1
LED sequence: L
```
