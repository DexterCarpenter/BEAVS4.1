# BEAVS 4.1

## Overview

This repository contains the software for BEAVS 4.1

BEAVS 4 can be found [here](https://github.com/colinhalebrown/BEAVS4).

BEAVS 5 can be found [here](https://github.com/SCRT-Capstone-2025-26/BEAVS5-2025-2026).

BEAVS 4.1 branches from BEAVS 5, incorporating the work done by succeeding capstone students on the project following myself and Colin Hale-Brown.

## How Run

To build the firmware see Arduino/BEAVS5_Main

Currently the project is setup to go into a larger python project and function
a module that can be imported normally. This means it will auto build on import
which is likely to change in the future.

If you want to build it yourself this project uses make and running make in the
Arduino directory will cause the simulation to be built. Running ``make exp``
will export the built python to different parts of the file structure where it is
expected.

To run the tests simply run ``pytest`` in the root.