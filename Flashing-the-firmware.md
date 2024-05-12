# Flashing Guide

You can either flash your module using the classic way by downloading and compiling the firmware yourself (check next section) or use the [web flasher](https://wgd-modular.github.io/ut-flash-8/) with google chrome.

The firmware of the module consists of two files that are located in the [firmware directory](https://github.com/wgd-modular/utf-8-samplified/tree/main/firmware). The `drum_samples.h` contains all 8-bit drum samples while the other one contains the actual code that needs to be compiled and flashed onto the Arduino Nano. Open the `.ino` file with the [Arduino IDE](https://www.arduino.cc/en/software). After that connect you your Arduino Nano via USB and click on upload. 