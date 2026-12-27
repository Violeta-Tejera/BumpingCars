# Bumping Cars

## Disclaimer

The information displayed here is provided as it is, you are using it at your own risk. Under no circumstances shall the author be liable for any kind of damages resulting from the use, misuse or inability to use of this code and information even though if the author had previously advised of the possibility of such damages.

## Summary

The main purpose of this project is to develop a bumping car robot for the _I Jornadas del <a href="https://crm-uam.github.io/">Club de Robótica y Mecatrónica</a>_ and other events in which these robots may be used as a fun activity for the attendees.

These robots are based on ESP32 and use bumpers to manage the bumping mechanic of the game, as well as an array of 3 leds to manage their health counters. The <a href="https://bluepad32.readthedocs.io/en/latest/">Bluepad32 library</a> has been used communicate both the robot and the gamepad. 

## Components

- WeMos D1 ESP32 WROOM WiFi (It doesn't have to be this exact board; any ESP32 board with the required pins and Bluepad32 support will work)
- L298n Motor Driver
- DC Gear Motor with Tire Wheels. Gear rate 1:48. 240 rpm. (I don't recommend going with wheels much faster than those, unless you want to have GTA 7 before 6 is released!)
- 2 bumpers
- 9V battery holder + battery (Connected to board)
- 4 AA battery holder + 4 AA batteries (Connected to motor driver)
- Caster Wheel
- Methacrylate chassis (The one you get from most motor kits)

Other:

- Various wires
- Soldering tin
- Glue sticks
- Gamepad (Check out The <a href="https://bluepad32.readthedocs.io/en/latest/supported_gamepads/">Bluepad32's supported gamepad list</a> for more info on this, although some knockoff versions of famous controllers worked out fine for me as well as OG versions)

A repurposed 3D parallelepiped was used as a fender for the the bumping cars, enabling the participants to use it to activate the bumpers in their opponent's robot.

![Components in the Robot](imgs/components.png)

### Circuit

![Circuit](imgs/bumping_cars_circuit_bb.png)

#### LED Array

<table align="center">
  <tr>
    <td valign="middle">
      <img src="imgs/led_array.png" width="500"/>
    </td>
    <td valign="middle">
      <img src="imgs/led_circuit.png" width="500"/>
    </td>
  </tr>
</table>

## Algorithm 

A very straightforward algorithm was implemented. Each time a bumper is activated, a led in the array will shut down. Once all leds are shut off, the robot will stop moving (aka. it dies).

## Instructions of use

Connect the batteries to the robot and place it on the floor. Afterwards, pair the controller to the robot as per your controller's instructions. 

## License

This project is protected by the Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0) license.

[![CC BY-NC-SA 4.0][cc-by-nc-sa-image]][cc-by-nc-sa]

[cc-by-nc-sa-image]: https://licensebuttons.net/l/by-nc-sa/4.0/88x31.png
[cc-by-nc-sa]: https://creativecommons.org/licenses/by-nc-sa/4.0/

### Extra Usage Restrictions

The use of this project's materials for training, fine-tuning or developing Artificial Intelligence (AI) and Machine Learning (ML) models is expressly prohibited without prior written permission from the original author.

This restriction applies to the entire project, including but not limited to:
- Source code (.cpp, .h and other files)
- Hardware designs and wiring diagrams.
- Documentation and README files.
- Images, illustrations and other project assets.

Accessing, downloading or reproducing this project does not constitute permission to use its materials for AI training.
