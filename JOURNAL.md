# Hackpad Journal

Project page: https://fabricate.hackclub.com/projects/1576

Total time logged: 4h

---

## PCB
**November 26, 2026 · 2h**

I made the schematic for the hackpad and chose the XIAO nRF52840 because it has built-in Bluetooth and battery support, which makes it easier to use.
I tried to make the PCB as small and as thin as possible.i also added 5 ;eds as a status indicator and also for battery percentage.It would light blue 
when it is ready to pair and green when it is paired . An di also included a 0.9 inch OLED also for displaying time , battery percentage and config 
number because i want it to have different configs like when i am gaming i can set it to gamming profile and it would change the key map accordingly (I am 
planning to have multiple configs)
![](https://fabricate.hackclub-assets.com/ecdb585d35ec802040a3512f4c7a0eb19de8211ca3ec9f5a743cabb74ba56685/image-png/Screenshot%202026-11-26%20073557.png)

Then I routed all the parts. I tried many layouts, but this one had the smallest footprint, so I chose it. I shifted the XIAO to back side of the PCB to
save space. All the leds are placed verticaly on the left side so it can act as a battery indicator and the rotary encoder is on top right bcz it feels 
natural. 

![](https://fabricate.hackclub-assets.com/9fbd55987df7046d6786a0e655e4353db124186b15d2988642f3c9cd44a1765a/image-png/Screenshot%202026-11-26%20073914.png)

---

## 3D design
**November 26, 2026 · 2h**

Created a 3D enclosure with a transparent cover so I can see the LEDs. The enclosure is really thick because of the battery. I have the mounting holes in 
the middle of the PCB because i wanted the size of the PCB to be as small as possible. I also did not make cut-outs for the LEDS bcz the cover is tranparent\
translucent so need of a cut-out. Lastly i added the HACKPAD text on the underside 

![](https://fabricate.hackclub-assets.com/3c85a27e2e630f88a066f75f1251cd7a7d2b05fcd72d1b0a32158318efd7364b/image-png/Screenshot%202026-11-26%20091134.png)
![](https://fabricate.hackclub-assets.com/2ad2392b0397a6a2642e16e026b9ce3c3f5ca764eb4903460981123ccfc253e7/image-png/Screenshot%202026-11-26%20091116.png)
![](https://fabricate.hackclub-assets.com/673392f2a2daee45ec3748da2f062a700f86d97457b96b8251969106a660d054/image-png/Screenshot%202026-11-26%20091126.png)

The basic firmware is also done, and I did use AI for it. I think it's ready to ship now.
