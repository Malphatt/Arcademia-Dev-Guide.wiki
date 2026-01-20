# Controls
This page contains information about the control scheme of the arcade machine. If you are developing a game for the Arcademia project, you must follow this control scheme.

The arcade machines have a keyboard mapper, which means that it will send both a controller input and a keyboard input. It is important to note that you **must** use the keyboard input **ONLY** for the controls of your game. If you wish to emulate this on your own computer for testing, I recommend installing [JoyToKey](https://joytokey.net/en/download) and following the control scheme below.

If you are using Unity to develop your game, you can use the [Unity Input Actions File](https://github.com/Malphatt/Arcademia-Dev-Guide/blob/main/Arcademia.inputactions) provided in this repository to set up the controls for your game.

## Bindings
Here is depicted the control scheme of the arcade machine. There are two joysticks and six buttons for each player (plus the start and exit buttons).
<p align="center">
    <img width="500" src="https://raw.githubusercontent.com/Malphatt/Arcademia-Dev-Guide/refs/heads/main/Assets/ButtonBoard.png" style="margin-top: 1rem;">
</p>

It is also worth noting that the Arcade Machines in South Africa (Vaal and Potch) don't have a Start Button, so there is no need to listen for those button inputs in your game. Instead of the standard Input Actions provided above, I recommend using [the ZA version](https://github.com/Malphatt/Arcademia-Dev-Guide/blob/main/Arcademia%20ZA.inputactions).

### Joysticks
| Direction | Player 1       | Player 2 |
|-----------|----------------|----------|
| Up        | `Up Arrow`     | `W`      |
| Left      | `Left Arrow`   | `A`      |
| Down      | `Down Arrow`   | `S`      |
| Right     | `Right Arrow`  | `D`      |


### Buttons
| Button | Player 1 | Player 2    |
|--------|----------|-------------|
| Exit   | `Esc`    | `Q`         |
| Start  | `Enter`  | `Backspace` |
| A      | `Z`      | `F`         |
| B      | `X`      | `G`         |
| C      | `C`      | `H`         |
| D      | `V`      | `J`         |
| E      | `B`      | `K`         |
| F      | `N`      | `L`         |