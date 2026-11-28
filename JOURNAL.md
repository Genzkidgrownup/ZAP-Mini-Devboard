---
title: "ZAP-MINI devboard"
author: "Ayush sen"
description: "IZAP-Mini is my own devboard designed with RP2040 . IT features stuff like 133MHz clock speed which can be overclocked to 200MHz with 264KB of embedded SRAM."
created_at: "2026-10-28"
---

# 28 November : Designed part 1 of schematic 

Hey so in this session , i started with understanding what MCU we are gonna use , then i moved to how many decoup capacitors we need and so i get to know , we need 0.1uF capacitors per  IO VDD pins and all
So i got to learn that we need 8 0.1uF caps , per IO VDD pinss and one 1uF capacitor for each power lineee.... placed all the decoup caps needed in both the power rails (3.3V and 1.1V).
Then i used USB-C-Receptable_16p ( why 16 pins cause it's the one which is readily available) 
Then i got to learn that USB-C shield pins should be internally connected with GROUND to reduce EMF 
D+ and D- pins we need for uploading data to our RP2040 ( differential pairs )
and ccu pins for letting USB C work , like need to enable them
so i added the resistors it needed(5.1k to ground with the CCU pins (pull down resistors))
and add some decoups to the NCP1117 -3.3 V for regulating the voltage to RP2040's logic voltage 
ADDed the 12Mhz osscilator wired it up with XIN and XOUT.
That's all i did in this Session and learned  many things ,also faced probblem that i couldnt find USB-C-RECEPTABLE_14p which is used for devboards normally but they were not available so i used the 16pin version because it is not that complex as 24 pin one and will work fine with Devboard.
timelapse 1 = https://lapse.hackclub.com/timelapse/uMADukff2r4a
timelapse 2 = https://lapse.hackclub.com/timelapse/5v9NiWJ4L790
<img width="785" height="676" alt="image" src="https://github.com/user-attachments/assets/9cb1550f-bc08-4995-808b-0d8c9236f9d3" />
<img width="805" height="643" alt="image" src="https://github.com/user-attachments/assets/be8c1489-f3f6-4fd3-8da9-c7bd1b139cb3" />
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/d8511f71-0f81-47ea-80ca-4881273122a2" />






**Total time spent: 1 hours and 37 minutes**

