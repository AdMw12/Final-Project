# Final-Project
By Adrian Williams

This is a tic-tac-toe game that requires 2 players. First, decide who is player X and who is player O and then alternate turns to be the first to make a straight line in any direction including diagonally. Your button choice will be reflected on the LED, which will light up accordingly. You will also see the game running in the terminal if you prefer a clearer experience; the game runs the same way regardless but the terminal allows you to see messages about who won, how to play, etc. To start the game, the first player must press any button to select a position, and the game will repeat rounds indefinitely until the program is ended, making the games much easier and quicker to cycle through. The program will automatically reset the first turn back to X, so players should take turns going first each round for fairness. Lastly, to restart the round, simply wait 5 seconds, and the LED's/terminal will display the reset game and a message telling you when you may continue. To start the program copy the code into a coding software and hit run.
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

How to build:
- 1 breadboard
  <img width="246" height="270" alt="image" src="https://github.com/user-attachments/assets/48158c7d-27ae-4077-8580-a23d24962c8e" />

- 9 LED's (any color for simplicity, but if you would like to enchance the game even further add 9 color changing LED's instead)
  <img width="318" height="270" alt="image" src="https://github.com/user-attachments/assets/a660d606-dc18-4d2c-a802-45243a783887" />

- 1 keypad
  <img width="384" height="378" alt="image" src="https://github.com/user-attachments/assets/0c0b5357-2395-48f6-b358-2af4a3b6f506" />

- 3-5 1k ohm resistors depending on layout
  <img width="261" height="270" alt="image" src="https://github.com/user-attachments/assets/55ae0b6f-5fda-43a6-92c1-0ae9b8c3c9a7" />

- 20 circuit wires
  <img width="357" height="270" alt="image" src="https://github.com/user-attachments/assets/5b82bc54-7e16-4b5a-959a-e80d1d17ddd2" />

- GPIO pin out + Raspberry Pi
  <img width="417" height="292" alt="image" src="https://github.com/user-attachments/assets/e5b9ef5d-3e55-48f4-9786-8cd7d245a960" />







Diagram set up:

<img width="1691" height="1401" alt="Final-Proj-Diagram" src="https://github.com/user-attachments/assets/6cad1517-3518-4baf-8428-2cb84a1904ea" />










Flow chart: 

<img width="1101" height="942" alt="final proj flowdiagram drawio" src="https://github.com/user-attachments/assets/b5957a8c-c993-4677-bbc8-25ffe33a9745" />



  Code Software:
  - python coding software required
  - imports:
    time
(already included in most linux standard libraries, no installation needed most likely)

    board
(use "pip" via "adafruit-blinka" and after downloading the manufacturer's software save it to your coding software's settings)

    digitalio
(included with Raspberry Pi as its main software for using LED's or other components easily)
  
    adafruit_matrixkeypad
(installation is variable, use the links provided below, the first one includes not only the pin out of the keypad but also the installation instructions for keypad use)

- linux installation required for all imports which can be found online or registered in your linux library.

  
- helpful sites for installation of wiring:
  
  https://learn.adafruit.com/matrix-keypad
  https://gpiozero.readthedocs.io/en/stable/recipes.html


  
