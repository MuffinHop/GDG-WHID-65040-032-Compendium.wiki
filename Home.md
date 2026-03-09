GDG WHID-65040-032 is a Graphics Display Adapter, which contains MZ-700's M60719 display adapter but also a whole other chip with bitplane graphics.
# Bitplane Graphics 
## What a pain for the Z80
The Z80 CPU found in the MZ-800 isn't well suited for handling true bitplane graphics.
Bitplane graphics are better known from the 16 and 32-bit systems of the time like Amiga and Atari ST. Also later Sharp MZ systems like the MZ-1500 and 2500 used bitplanes but with the character graphics which made them more usable compared to how the bitplane graphics are organised in the MZ-800.
## How does it work
![How Bitplanes work](https://raw.githubusercontent.com/MuffinHop/GDG-WHID-65040-032-Compendium/refs/heads/main/bitplanes0.png)

Each bit plane can be written to independently. The contents of the four bit planes are used to generate pixels, with the four bits that control the color of each pixel coming from the four planes. 

![How Bitplanes work](https://raw.githubusercontent.com/MuffinHop/GDG-WHID-65040-032-Compendium/refs/heads/main/Bitplanes.png)
![alt](https://raw.githubusercontent.com/MuffinHop/GDG-WHID-65040-032-Compendium/refs/heads/main/bitplanes2.jpg)
![alt](https://raw.githubusercontent.com/MuffinHop/GDG-WHID-65040-032-Compendium/refs/heads/main/bitplanes3.jpg)

The system supports setting the palette but it has to be set up.

![alt](https://github.com/MuffinHop/GDG-WHID-65040-032-Compendium/blob/main/bitplanes5.jpg)
![alt](https://github.com/MuffinHop/GDG-WHID-65040-032-Compendium/blob/main/bitplanes4.jpg)
