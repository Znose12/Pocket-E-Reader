# Pocket-E-Reader
Mini portable e-reader that should hopefully fit inside the pocket of your pants

# Goal of the project

I wanted to build an open-source E-reader with instructions that are simple enough to follow as many designs online are not explained very well, while attempting to keep it as cost effective as possible (E-readers are very expensive). 

This is also my first "large scale" electronics project, as I am relatively new and want to learn as much as possible, so I figured this would be an interesting starting point.

Ultimate goal is for manga readability 

# Main Point of Difficulty

E-ink displays require a "high driving voltage (25-40V)" unlike its LCD/OLED counterparts because it must generate an electric field to physically move charged pigment particles inside each microcapsule. Effectively there are nanoparticles (black, white, maybe other colors sometimes although its quite rare) that need to be moved through a liquid medium inside the microcapsules, the issue with this is it must overcome physical properties such as drag, electrostatic force... etc.

The nice thing about this, is that it doesnt cost any power to hold an image or piece of text once it loads in (because nothing is moving).

# Project Versions
- V1: Barebones version, completely broken, not much functionality, mostly learning KiCad and how components work, only printed the PCB (Attempted to Poorly Solder it, see V1 for images and files for whatever reason), relied on a really weak STM32.

- V2: Most up to date version currently, overhauled the design completely, switched to an ESP32 WROOM model for a greater number of pins and accessibility, no battery (wired), everything (all the components tested and functional (BESIDES THE E-INK DISPLAY), the boost converter is functional (from the voltage and continuity tests I performed, however the FPC connector that was chosen does not properly accept my E-ink FPC ribbon).

- V3: Changing the E-ink FPC connector for top down connector, battery and wire powered, power buttons... (Maybe front light driver, although I am considering leaving that for modeling the shell).
    - Currently working on V3... Ongoing (hopefully completed by January 5th)

# Photo of most recent Schematic and of PCB
<img width="739" height="1432" alt="TopDownViewV2" src="https://github.com/user-attachments/assets/3c9407d7-2c22-4e2e-98df-0136ccd1ff36" />
<img width="1360" height="762" alt="Screenshot 2026-12-31 175915" src="https://github.com/user-attachments/assets/ca72a37a-1010-4d23-851f-b69babd38f96" />
