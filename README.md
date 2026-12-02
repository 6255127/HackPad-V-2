# Hackpad

A small wireless macropad with 9 keys, a rotary encoder and an OLED screen. It works over Bluetooth or USB-C, and it runs off a little LiPo battery that charges through the same USB-C port.

![](https://fabricate.hackclub-assets.com/673392f2a2daee45ec3748da2f062a700f86d97457b96b8251969106a660d054/image-png/Screenshot%202026-11-26%20091126.png)

## What's on it

- 9 keys in a 3x3 grid
- A rotary encoder (volume by default)
- 5 LEDs that show battery level while charging, go green when it's full, and blink blue when it isn't paired
- A 2.42" OLED
- Seeed XIAO nRF52840 as the brain, since it already has Bluetooth and battery charging built in

## The PCB

I picked the XIAO nRF52840 so I wouldn't have to build the Bluetooth and charging parts myself. I tried a bunch of layouts and kept the one with the smallest footprint.

![](https://fabricate.hackclub-assets.com/ecdb585d35ec802040a3512f4c7a0eb19de8211ca3ec9f5a743cabb74ba56685/image-png/Screenshot%202026-11-26%20073557.png)
![](https://fabricate.hackclub-assets.com/9fbd55987df7046d6786a0e655e4353db124186b15d2988642f3c9cd44a1765a/image-png/Screenshot%202026-11-26%20073914.png)

## The case

It has a clear cover so you can see the LEDs. It's pretty thick, and that's because of the battery.

![](https://fabricate.hackclub-assets.com/3c85a27e2e630f88a066f75f1251cd7a7d2b05fcd72d1b0a32158318efd7364b/image-png/Screenshot%202026-11-26%20091134.png)
![](https://fabricate.hackclub-assets.com/2ad2392b0397a6a2642e16e026b9ce3c3f5ca764eb4903460981123ccfc253e7/image-png/Screenshot%202026-11-26%20091116.png)
link TO ONSHAPE DOUCUMENT  ↓
 https://cad.onshape.com/documents/a1258abe7835c1d99e1839d4/w/b420b62693a018b47ee69c82/e/7b37c16767227e3b783a082b
## Firmware

The firmware is basic, and AI helped write it. It sends keys over Bluetooth and USB, and drives the LEDs and screen.

## BOM
# Hackpad BOM

| # | Part | Qty | Unit Price (USD) | Line Total (USD) | Link |
|---|---|---|---|---|---|
| 1 | Seeed XIAO nRF52840 (not Sense) | 1 | $10.50 | $10.50 | [link](https://www.desertcart.ae/products/416219032-xiao-nrf52840) |
| 2 | Kailh Choc v1 low-profile switch | 9 | $0.60 | $5.40 | [link](https://keeb.io/products/kailh-choc-low-profile-switches-v1) |
| 3 | Choc MBK blank keycaps 1u (pack of 10) | 1 | $4.25 | $4.25 | [link](https://splitkb.com/products/blank-mbk-choc-low-profile-keycaps) |
| 4 | 1N4148W diode SOD-123 | 9 | $0.02 | $0.18 | [link](https://www.lcsc.com/product-detail/C83528.html) |
| 5 | SK6812 MINI-E LED | 5 | $0.05 | $0.25 | [link](https://www.lcsc.com/product-detail/C5149201.html) |
| 6 | EC11 rotary encoder + knob | 1 | $2.98 | $2.98 | [link](https://keeb.io/collections/foldkb/products/rotary-encoder-ec11) |
| 7 | 2.42in OLED SSD1309 128x64 (Waveshare) | 1 | $12.99 | $12.99 | [link](https://www.waveshare.com/product/2.42inch-oled-module.htm) |
| 8 | LiPo 3.7V 500mAh protected, JST-PH plug | 1 | $7.95 | $7.95 | [link](https://adafruit.com/products/1578) |
| 9 | SMD slide switch (PCM12 type) | 1 | $0.15 | $0.15 | [link](https://www.lcsc.com/search?q=PCM12) |
| 10 | Capacitor 100nF 0805 | 5 | $0.01 | $0.05 | [link](https://www.lcsc.com/search?q=100nF%200805) |
| 11 | Capacitor 10uF 0805 | 1 | $0.03 | $0.03 | [link](https://www.lcsc.com/search?q=10uF%200805) |
| 12 | Resistor 330 ohm 0805 | 1 | $0.01 | $0.01 | [link](https://www.lcsc.com/search?q=330R%200805) |
| 13 | Resistor 4.7k 0805 | 2 | $0.01 | $0.02 | [link](https://www.lcsc.com/search?q=4.7k%200805) |
| 14 | Custom PCB (5 pcs) incl. shipping to Qatar | 1 | $20.00 | $20.00 | [link](https://jlcpcb.com) |
| 15 | JST-PH SMD socket for battery | 1 | $0.20 | $0.20 | [link](https://www.lcsc.com/search?q=JST%20PH%202pin%20SMD) |
| 16 | Pin header 2.54mm | 1 | $0.10 | $0.10 | [link](https://www.lcsc.com/search?q=pin%20header%202.54mm) |
| 17 | M2 screws, standoffs, nuts kit | 1 | $3.00 | $3.00 | [link](https://www.aliexpress.com/w/wholesale-M2-standoff-screw-kit.html) |
| 18 | Case (3D printed filament or print service) | 1 | $3.00 | $3.00 | [link](https://qatar.jazp.com/qa-en/arduino) |
| | **TOTAL** | | | **$71.06** | |


