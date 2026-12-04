---
title: "EchoKey"
author: "TheAbsoluteMin"
description: "A Bluetooth smart pen that transforms handwritten notes into digital text."
created_at: "2026-06-04"
---

# Log 1: 6.4.2026 - My 1st devlog - Beginning of a Hackpad

Timelapse <a href="https://lapse.hackclub.com/timelapse/FC_v2vy3fczr">link</a>.

** Please note that this [Devlog](https://stardance.hackclub.com/projects/6806) was imported from Stardance. **

Hello! This is the beginning of…

… my Hack Club journey

… my Stardance journey

… my Hackpad journey

As it was my first time using KiCad and I had ambitious plans, I ran into many problems including pinout conflicts and some trouble with wiring and footprints for each symbol. However, after roughly 2 hours of designing the schematics and changing my button matrix from 4x4 to 3x3 to 3x3 that included a rotary encoder switch, I updated my PCB to see my progress. I have yet to discover a purpose for my hackpad…

<img width="1429" height="860" alt="image" src="https://github.com/user-attachments/assets/77fe45d8-8d73-4d84-919e-e70d82506270" />
<img width="787" height="689" alt="image" src="https://github.com/user-attachments/assets/6c662739-81da-466c-a77d-2c0b48057868" />

Until then, TheAbsoluteMin out!

**Total time spent: 1.8 hours**

---

# Log 2: 6.5.2026 - Adjusting Schematics

Timelapse Part 1 <a href="https://lapse.hackclub.com/timelapse/jnHnmRvD6uzY">link</a>.
Timelapse Part 2 <a href="https://lapse.hackclub.com/timelapse/bM4HrjNb66xa">link</a>.

** Please note that this [Devlog](https://stardance.hackclub.com/projects/6806) was imported from Stardance. **

Hi again! After some research and reading, I decided to update my schematics for my hackpad. This included using global variables to replace the messy wiring I had previously for easy future reference.

I have always been fascinated with backlit LEDs, so I decided to implement them in my design. However, I ran into many symbol and footprint library conflicts along the way. Since I did not have the actual switches nor LEDs, I had to rely on numerous inconsistent old references. In the end, I ended up using the original switch footprint!

After some time thinking, I decided to use a different library which promised a different approach. I changed the LEDs’ footprints (again!). Unrelated but important, I decided to follow standard schematics wiring for power global variables so I could translate the increased wiring thickness for the LED powerlines to the PCB.

<img width="818" height="690" alt="image" src="https://github.com/user-attachments/assets/ad6d7d40-b607-40f8-bce3-13bf88515451" />

Until then, TheAbsoluteMin out!

**Total time spent: 2.5 hours**

---

# Log 3: 6.6.2026 - Hackpad PCB Design

Timelapse <a href="https://lapse.hackclub.com/timelapse/R-Lok60rAeRo">link</a>.

** Please note that this [Devlog](https://stardance.hackclub.com/projects/6806) was imported from Stardance. **

Hello! Today, in additon to adding a passive buzzer to my hackpad, I spent a good portion of time working on the PCB design and routing. It was especially challenging and time consuming as I had to determine the routing for so many components!

With that, I am pleased to share with you that I have decided on the purpose of my hackpad…

…I am hoping to turn it into a custom Pocket Operator!

Now, I just have to figure out how to solve the 32 errors and 31 warnings the KiCad DRC flagged…

<img width="598" height="720" alt="image" src="https://github.com/user-attachments/assets/baf72081-c54f-4d8e-b5c2-26185a0caa4b" />

Until then, TheAbsoluteMin out!

**Total time spent: 3.5 hours**

---

# Log 4: 6.7.2026 - Minor PCB Parts Adjustments

Timelapse <a href="https://lapse.hackclub.com/timelapse/TkbHmnJH4lMN">link</a>.

** Please note that this [Devlog](https://stardance.hackclub.com/projects/6806) was imported from Stardance. **

Hi! After referencing passive buzzer guides I realized that I needed resistors, not diodes, for it, so I updated the schematics and PCB. I figured out the errors were simply because of the LED holes, which were made by default of the LED library, so after dismissing them, I was ready to move on to designing the hackpad case!

<img width="492" height="592" alt="image" src="https://github.com/user-attachments/assets/05691821-35e1-4611-b7c4-de970f52da3e" />

Until then, TheAbsoluteMin out!

**Total time spent: 1 hour**

---

# Log 5: 6.9.2026 - Hackpad CAD Design

Timelapse <a href="https://lapse.hackclub.com/timelapse/mBvQilO03y46">link</a>.

** Please note that this [Devlog](https://stardance.hackclub.com/projects/6806) was imported from Stardance. **

It was my first time using Autodesk Fusion for CAD, and I immediately learned that the tools greatly differed from Tinkercad. After about 4 hours, I finally began to adapt to the new tools, and I almost completed my hackpad case! I still need to figure out how to add 16mm screws in a case only about 14mm tall… 

<img width="1357" height="709" alt="image" src="https://github.com/user-attachments/assets/bb9c1f14-0e05-4809-87c4-e1f8c6f25221" />

Until then, TheAbsoluteMin out!

**Total time spent: 4.3 hours**

---

# Log 6: 11.14.2026 - Schematics Remake!

Timelapse <a href="https://lapse.hackclub.com/timelapse/yJHmyyOfqdHM">link</a>.

After almost 5 months, I have finally revisited my macropad project! This time, I have a new idea, which reimagines the macropad. Instead of carrying around a sizable boxy macropad, you can keep a tiny, sleek dongle inserted into your computer. Instead of spending a couple seconds figuring out which key to press, you can simply speak out your desired macro in milliseconds. Instead of adding another physical key to your macropad for every new macro, you can effortlessly code a new one without changing the hardware.

Now, I will introduce to you the Version 2 of my macropad: EchoKey.

In a single sentence, EchoKey is a compact USB dongle PC buddy for your everyday voice commands.

For the new schematics and PCB, I am using EasyEDA Pro. It took me a while to set up the schematics since I also had to find the exact LCSC part for each component, so ordering the PCB and PCB assembly will be seamless later.

I started with the ESP32-S3FH4R2 MCU, which I chose because of its unique specifications. Its 2 MB of embedded PSRAM is a great buffer for running a local tiny AI to recognize and buffer voice commands from a MEMS I2S microphone (which I will include later). Its 4 MB of embedded flash is also great for storing many macros. With built-in USB Human Interface Device (USB HID), the MCU can send the macro tied to the voice command to the computer via USB-A.

<img width="1813" height="985" alt="image" src="https://github.com/user-attachments/assets/2f08db80-99fd-4748-bed8-eccb7347894c" />
<img width="1819" height="989" alt="image" src="https://github.com/user-attachments/assets/3fbb4068-4404-438c-96de-2d2cba1006a0" />

After placing the chip, I used the official reference schematics to begin placing the required passives.

<img width="1813" height="985" alt="image" src="https://github.com/user-attachments/assets/275e1535-6eee-4c4a-9e8d-d6c1344d351c" />

Since I did not need the WiFi/Bluetooth capabilities, I left the antenna pin (LNA_IN) floating.

<img width="1813" height="985" alt="image" src="https://github.com/user-attachments/assets/4cd76d10-6ed7-41e0-b73b-0dfd9176f6e7" />

I began finding the capacitors for the power rails.

<img width="1813" height="985" alt="image" src="https://github.com/user-attachments/assets/a17b9495-13ea-4d96-b96c-c1ee71e79fc7" />

Then, I placed the 40MHz crystal oscillator for the MCU.

<img width="1813" height="985" alt="image" src="https://github.com/user-attachments/assets/22864b67-5430-440d-bd1f-5a2caa8cd4e4" />

I made sure to add a button circuit and pull up resistors on the CHIP_PU and GPIO0 Boot pins.

<img width="1813" height="985" alt="image" src="https://github.com/user-attachments/assets/b2e471a8-c67f-4af3-85e9-bc2ed27ccb1c" />
<img width="1813" height="985" alt="image" src="https://github.com/user-attachments/assets/e0bb8551-ad8f-49c1-a864-036e4440d273" />

**Total time spent: 1.7 hours**

---

# Log 7: 11.15.2026 - Finalizing Schematics

Timelapse <a href="https://lapse.hackclub.com/timelapse/uQCoOLMX6Ctl">link</a>.

I read through the Schematic Checklist, and I first made sure to isolate the bootstrapping pins.

<img width="1824" height="977" alt="image" src="https://github.com/user-attachments/assets/5ff7bef6-47ba-4b66-88d8-35b632ea2ac1" />

Then, I began to build the power blocks. In order to minimize my dongle's size, I used the USB-A male part. I also included the USBLC6-2SC6 ESD protection.

<img width="1824" height="977" alt="image" src="https://github.com/user-attachments/assets/27472a98-8246-4115-8396-90ddd7b5de23" />

The data sheet recommended series resistors on the USB data lines, so I added 22 ohms resistors.

<img width="1824" height="977" alt="image" src="https://github.com/user-attachments/assets/9aa15a14-0ca5-4070-aa6f-5e30746ff5de" />
<img width="1824" height="977" alt="image" src="https://github.com/user-attachments/assets/379218a0-1b4b-4701-880a-4273e17ad91f" />

After that, I needed to route the 3V3 LDO. I checked the datasheet on LCSC for the AP2112K-3.3TRG1.

<img width="1784" height="984" alt="image" src="https://github.com/user-attachments/assets/cedc32e5-46f8-4b8f-bc17-1520cfcb294a" />
<img width="1784" height="984" alt="image" src="https://github.com/user-attachments/assets/2e0a9fab-c5de-4e46-8cb1-9c43b82da912" />

I wired the LDO accordingly on my schematics.

<img width="1784" height="984" alt="image" src="https://github.com/user-attachments/assets/3876ad85-9640-4ff7-9293-d6be9f5f090e" />

Then, I went searching for a microphone that would capture the voice commands for my dongle.

<img width="1784" height="984" alt="image" src="https://github.com/user-attachments/assets/ef36bfc3-84c6-42d4-a73f-abad92693bd9" />

I settled on the ICS-43432 I2S MEMS microphone. I wanted to use the newer ICS-43434 one, but despite being cheaper, it did not allow for economic PCBA.

<img width="1784" height="984" alt="image" src="https://github.com/user-attachments/assets/f50106ef-7692-4036-af09-3f267fd57fce" />

After finding the example circuit diagram from the datas sheet, I routed the microphone.

<img width="1784" height="984" alt="image" src="https://github.com/user-attachments/assets/33a9f2e0-06f6-4cd3-90c2-4bc3c7a49f3d" />
<img width="1819" height="977" alt="image" src="https://github.com/user-attachments/assets/5ad786f7-a64e-4941-9bf0-4b0c2adff9a0" />

Since my dongle already used USB HID, I realized that it could also manage all my passwords! Thus, I added the ATECC608C cryptographic chip, which will securely store keys to protect passwords. With that, I could simply tell my dongle to log into multiple sites for me!

<img width="1819" height="977" alt="image" src="https://github.com/user-attachments/assets/1efbfec6-e520-4f00-873f-7e38f118db3b" />

The data sheet on LCSC for the chip was actually outdated (it was an older model of the chip), so I had to download the data sheet from the JLCPCB part page. Still, there was no example circuit, so I visited the Microchip website for their sample circuit.

<img width="1819" height="977" alt="image" src="https://github.com/user-attachments/assets/ea10ae06-3edc-4f9d-b527-a8ff75ce9f03" />

I also referenced Adafruit's design as well to make sure I wired the chip correctly since Microchip's circuit design was a somewhat complicated and unnecessary for my purposes (they wired multiple cryptographic chips together while I only needed one).

<img width="1792" height="988" alt="image" src="https://github.com/user-attachments/assets/ed420010-2d91-483c-812b-dd3226c19a74" />

Finally, I wired an RGB LED that would signify that the dongle was working properly.

<img width="1792" height="988" alt="image" src="https://github.com/user-attachments/assets/2c6abffb-9506-42ec-828a-0dbe14dec368" />


**Total time spent: 2.8 hours**

---

# Log 8: 11.18.2026 - Starting PCB Placement

Timelapse <a href="https://lapse.hackclub.com/timelapse/6qZBdIVC0H0D">link</a>.

As I began to work on my PCB, I first drew the border outline with the rectangle tool.

<img width="1814" height="984" alt="image" src="https://github.com/user-attachments/assets/36bd2c28-87c7-44f0-bb02-a5f24f28dec9" />

I then placed the USB-A male part on the right side, so I could visualize how much room I had for the rest of the components.

<img width="1814" height="984" alt="image" src="https://github.com/user-attachments/assets/4fce2ec2-b76a-405f-8d8c-0e42a669de3a" />

I began placing the passives and ESD protection chip for the USB-A, and I quickly realized that I may need to make the border a little bigger.

<img width="1820" height="989" alt="image" src="https://github.com/user-attachments/assets/673bed4f-81c7-4081-8d61-538d872bc643" />
<img width="1820" height="989" alt="image" src="https://github.com/user-attachments/assets/4da630c0-b911-4afe-a515-636ba4dcc84b" />

The MCU would not fit!

<img width="1820" height="989" alt="image" src="https://github.com/user-attachments/assets/02aaa6f2-21db-4c1f-861a-289c8b33043a" />

Nonetheless, I tried filling up the space near the USB-A male part with the two buttons (for CHIP_PU and GPIO 0 boot) and the cryptographic chip.

<img width="1820" height="989" alt="image" src="https://github.com/user-attachments/assets/3d831edb-27f8-4bfd-9d61-2e5d235c34a4" />

I also tried to place the LDO above, but it left an odd gap, which made it difficult to make the dongle as compact as possible.

<img width="1820" height="989" alt="image" src="https://github.com/user-attachments/assets/5fec3464-1b34-442e-a1f2-e3db181a951e" />

I tried different methods, but I wasn't getting much better results.

<img width="1817" height="988" alt="image" src="https://github.com/user-attachments/assets/75ed3bd2-e749-4320-8ab4-9567096ad3be" />

Finally, I decided to make the border outline bigger, so I could fit traces as well.

<img width="1817" height="988" alt="image" src="https://github.com/user-attachments/assets/dc6d70e3-9f65-41d5-9292-f1317869a5ce" />

I settled on packing the passives together with the LDO in a compact square.

<img width="1817" height="988" alt="image" src="https://github.com/user-attachments/assets/d8dd8c44-dd95-4097-8456-97f94bdd420d" />

Naturally, I felt that the MCU should be in the middle of the PCB, but placing it there made it difficult to fit other components, like the big microphone.

<img width="1817" height="988" alt="image" src="https://github.com/user-attachments/assets/a01a010b-61e7-425f-9588-50b66e73e46d" />

Then, I came up with a new idea: rotating the MCU 45 degrees. This was my first time trying this technique, so I want to see if this helps fit more passives and tiny ICs in a dense PCB layout!

<img width="1817" height="988" alt="image" src="https://github.com/user-attachments/assets/93b77cef-8442-4a7a-aa34-bdb7724781ae" />

I began placing passives around the MCU, and I have to admit that I really liked how this method looked. 

<img width="1780" height="988" alt="image" src="https://github.com/user-attachments/assets/c9c1cdc7-306c-4e7b-b021-c1e433a1a23d" />
<img width="1780" height="988" alt="image" src="https://github.com/user-attachments/assets/8dbd4388-8efb-42c6-8faa-0f0573b732a7" />

However, one downside was using the measurement ruler tool to check for clearances. It does not cleanly snap onto rotated objects very well.

While placing the parts for the 40MHz crystal oscillator, I had to be careful since I needed to make sure that I still had enough space for traces.

<img width="1780" height="988" alt="image" src="https://github.com/user-attachments/assets/3f1a53a7-57e0-4d49-80c4-0ce618f5dc24" />

I had some trouble while placing the capacitors and pull-up resistors near the MCU power section as the pins were right next to each other, and ideally, I wanted the passives next to their respective pins. I played around with the placement since the main power section required 4 capacitors! Next to that was the GPIO0 boot pin and CHIP_PU pin, which needed more passives!

<img width="1780" height="988" alt="image" src="https://github.com/user-attachments/assets/06dcec8e-c38d-4df2-a4e2-5b44c88a4880" />
<img width="1816" height="980" alt="image" src="https://github.com/user-attachments/assets/044e8cf1-4324-4c8f-bb1e-54b1f4006ade" />

**Total time spent: 2.5 hours**

---

# Log 9: 11.19.2026 - Finishing PCB Placement

Timelapse <a href="https://lapse.hackclub.com/timelapse/Sy0QnugHpmZM">link</a>.

That LDO keeps bothering me no matter how I place it! It simply doesn't transition well with the 45 degree placement, and it is making me mad!

<img width="1816" height="980" alt="image" src="https://github.com/user-attachments/assets/fc433f7e-931e-4970-b233-06caa99f3153" />

After some thinking, I realized that I could simply rotate it as well!

<img width="1816" height="980" alt="image" src="https://github.com/user-attachments/assets/9eddae62-1628-47ed-b096-3a1a7b380213" />

I like that rotation so much that I decided to rotate the cryptographic chip as well to create a uniform theme, but I realized that it did not work for everything. It was simply too big.

<img width="1816" height="980" alt="image" src="https://github.com/user-attachments/assets/ba5eac8d-53af-44ff-bad9-50bc7e3dba63" />

I wanted to keep all the tiny passives, like the capacitors, rotated 45 degrees, but some would not fit easily, especially the decoupling capacitors.

<img width="1808" height="988" alt="image" src="https://github.com/user-attachments/assets/52e13b0e-217c-4d5a-b7be-1cc058c297a9" />

After some more experimentation, I got them to fit in like a puzzle.

<img width="1808" height="988" alt="image" src="https://github.com/user-attachments/assets/e2799fde-ff07-46f3-9858-aafdd217e80a" />
<img width="1808" height="988" alt="image" src="https://github.com/user-attachments/assets/a322e44e-b067-4d55-920e-68b548a37dce" />
<img width="1808" height="988" alt="image" src="https://github.com/user-attachments/assets/1ae0e4de-1202-4451-89b4-25075fc300df" />

While I had originally wanted to put the microphone at the end of the dongle, I decided that it was too big to fit there. Instead, I placed the RGB LED in the bottom left corner.

<img width="1808" height="988" alt="image" src="https://github.com/user-attachments/assets/f122cfe7-ce2e-4d21-af05-022bd96a0a99" />
<img width="1808" height="988" alt="image" src="https://github.com/user-attachments/assets/999b8562-5cbe-40c7-8fec-aff05001bd04" />

I put the microphone to the right of the LED.

<img width="1808" height="988" alt="image" src="https://github.com/user-attachments/assets/0de8661a-dbdd-4533-b302-377e2d382c3b" />

Since it did not leave much room for its passives (pull-down resistor and decoupling capacitor), I rotated it 45 degrees as well. Fortunately, there was enough room!

<img width="1808" height="988" alt="image" src="https://github.com/user-attachments/assets/9d383006-bab1-4408-af4d-0682623ec975" />

Placing the passives near the cryptographic chip was easier since I had a lot of empty space above it.

<img width="1813" height="989" alt="image" src="https://github.com/user-attachments/assets/1aa77449-008f-4f59-9450-a65cdceda83b" />

With that, all the placements were finished!

<img width="1813" height="989" alt="image" src="https://github.com/user-attachments/assets/bec5ec41-2106-4b7a-b871-ae0dad85ae88" />

I checked the 2D and 3D viewer to make sure that none of the copper pads were overlapping.

<img width="1813" height="989" alt="image" src="https://github.com/user-attachments/assets/d78c2017-dac6-409c-80ed-86b94ecc8c2d" />
<img width="1813" height="989" alt="image" src="https://github.com/user-attachments/assets/2ae4e2bb-443d-40de-b6c4-9e415b3518d3" />

However, in order to make sure that the clearances were enough for JLCPCB to manufacture and to place components through PCBA, I tried my best to check that every part had at least a 0.3mm clearance between each other.

<img width="1813" height="989" alt="image" src="https://github.com/user-attachments/assets/b30f3e94-a5b4-49f9-9759-9f46e2eee841" />

Of course, I had to move some parts to create a greater clearance.

<img width="1813" height="989" alt="image" src="https://github.com/user-attachments/assets/92b17a85-b143-4454-8132-0a571e23e1ea" />

Finally, I was ready to begin routing! I first began to route the USB data lines. I chose to use a trace width of 0.2 mm with a trace to trace clearance of 0.1 mm for the differential pairs. While it did not achieve a perfect 90 ohms impedance, I chose 0.2mm since it was the width of the MCU pins. 

<img width="1816" height="979" alt="image" src="https://github.com/user-attachments/assets/b407de43-ab50-4576-93d6-74b6a9884672" />

For some reason, EasyEDA Pro was giving me an error for my 0.1 mm setting, so I changed it to 0.102 mm. Another problem I encountered was that the data positive and data negative pins were swapped on the USB-A footprint compared to the MCU data pin order! This meant that I would not be able to route a clean differential pair. I first tried to route them by looping over, but obviously, the lengths did not match.

<img width="1816" height="979" alt="image" src="https://github.com/user-attachments/assets/63cd4778-3868-43b8-bb06-452c8e902aff" />

I then tried using vias, but it created a big mess.

<img width="1816" height="979" alt="image" src="https://github.com/user-attachments/assets/48516252-c57e-4800-9649-edc956beb875" />
<img width="1816" height="979" alt="image" src="https://github.com/user-attachments/assets/b76849b1-c185-4148-a86c-ce31215d6e0b" />

Then, I decided to place vias together at the ESD protection chip. That allowed me to route both USB data lines together on the back layer.

<img width="1816" height="979" alt="image" src="https://github.com/user-attachments/assets/23964b91-f345-4d55-9cf3-100bd0f93fd5" />

This was routing was much cleaner!

<img width="1815" height="1043" alt="image" src="https://github.com/user-attachments/assets/2d1fd773-fef3-485f-94f3-155f8460b215" />
<img width="1816" height="979" alt="image" src="https://github.com/user-attachments/assets/3e1a1d86-47df-4dcf-86c5-334ff8bb0646" />

I then began to route the power traces. For the 5V lines, I chose a width of 0.2 mm and a clearance of 0.2 mm in order to fit my traces on the top layer. I also did not need much current since I am not using WiFi nor Bluetooth.

<img width="1818" height="1040" alt="image" src="https://github.com/user-attachments/assets/8e6b7306-1e39-4333-b8b6-5256cfc1c492" />

It was a bit tricky to route the 5V line from the USB-A to the ESD protection chip since I had to enter from the right of the chip and then do a U-turn out to its 100nF capacitor.

<img width="1811" height="1028" alt="image" src="https://github.com/user-attachments/assets/2fd584c1-479c-4644-a64f-d9fdeeeb4fa8" />
<img width="1812" height="1033" alt="image" src="https://github.com/user-attachments/assets/191fe3b6-7690-4c9e-a38f-1c6d18e491ed" />

I hope to get more routing progress next time!

**Total time spent: 4.4 hours**

---

# Log 10: 11.20.2026 - Begin Routing PCB

Timelapse <a href="https://lapse.hackclub.com/timelapse/HEDAbL8ouOaK">link</a>.

I have to admit routing the 5V line was a bit risky since I had to loop the line around. I did my best to maintain a good clearance.

<img width="1917" height="1000" alt="image" src="https://github.com/user-attachments/assets/3aadacbb-1d2e-430c-b1fe-081df58300e7" />

After that, the LDO was relatively simple to route.

<img width="1917" height="792" alt="image" src="https://github.com/user-attachments/assets/8f76f177-0559-4d98-999f-19bdebd03265" />

Then, I began routing the MCU. I started with its 40MHz crystal oscillator. Since I had little space for the clock traces, I decided to use 0.127 mm wide traces. 

<img width="1917" height="791" alt="image" src="https://github.com/user-attachments/assets/a2087eb1-45d4-427e-9b47-a78286cacda8" />

Fortunately, there was enough room!

<img width="1917" height="792" alt="image" src="https://github.com/user-attachments/assets/fb98ffb6-3bdc-4484-ba7d-4b765017db8e" />

However, there was not enough space for a GND via for pad 2 of the crystal oscillator.

<img width="1917" height="792" alt="image" src="https://github.com/user-attachments/assets/de47040a-ac76-4069-9d21-8e48121aa5e1" />

Thus, I decided to simply connect the two GND pads together and break out GND vias above.

<img width="1917" height="792" alt="image" src="https://github.com/user-attachments/assets/6ccb2739-ac38-400e-99ca-9fab7206d145" />

As I was routing the decoupling capacitors for the power pins, I realized that I may have underestimated the size of the vias. I may have placed the components a little too close to each other, so I had to share GND vias between capacitors.

<img width="1917" height="790" alt="image" src="https://github.com/user-attachments/assets/82bed69e-8dda-4a09-a9cb-a6229b8580b9" />

After finishing that section, I looked back at my work, and I honestly thought I could have squeezed in dedicated GND vias. However, the amount of space is deceptive as the Design Rule Checker did not let me cleanly place vias there.

<img width="1917" height="792" alt="image" src="https://github.com/user-attachments/assets/2d423338-4fdb-40a1-96a3-6d5f256b3e5e" />

**Total time spent: 2.7 hours**

---

# Log 11: 11.21.2026 - Adjusting PCB Placement For Routing

Timelapse <a href="https://lapse.hackclub.com/timelapse/ohfJgeljYI6U">link</a>.

After I had routed the decoupling capacitors, I looked at the passives near the bottom right corner of my PCB, and I realized that I did not have enough space to break out vias. For example, I had a LED resistor, pull-up resistor, and a capacitor that all needed vias ($1N27, R_LED, GND nets) in one place!

<img width="1917" height="792" alt="image" src="https://github.com/user-attachments/assets/3155123e-0a9e-4797-aff7-69075df426ec" />

In order to make more space, I tried to move the microphone up a little bit, so I could some passives down, where there was more space to place vias.

<img width="1917" height="781" alt="image" src="https://github.com/user-attachments/assets/e70e8575-9032-4ab5-bf20-06f3ee66104f" />
<img width="1917" height="801" alt="image" src="https://github.com/user-attachments/assets/e72c5f9f-7412-4ba5-9224-f9c3a1c11480" />

I then tried to experiment with different rotations and placements of the passives while optimizing clearances.

<img width="1917" height="792" alt="image" src="https://github.com/user-attachments/assets/08bb14d8-abfc-47bf-8352-5106a2f24943" />
<img width="1917" height="797" alt="image" src="https://github.com/user-attachments/assets/e8da9bc1-5bcb-4ed3-899e-7457b1ca8f59" />
<img width="1917" height="782" alt="image" src="https://github.com/user-attachments/assets/7cb4ba51-9bda-433c-9dd7-0c4c4880a379" />

While doing so, I figured out a way to make rotated measurements much easier! It turns out by pressing alt+s to get "close snap", you could change the snap setting on and off. When it is off, the snap setting won't try to fix you into set intervals of measurements, and you can freely measure with greater precision!

<img width="1917" height="792" alt="image" src="https://github.com/user-attachments/assets/bcf7fa3b-8464-40b0-920e-6f99bff47ed0" />

It was quite annoying since I couldn't easily find a good place for all the passives. Wherever I placed one, it just seemed to close to another one or the border!

<img width="1917" height="787" alt="image" src="https://github.com/user-attachments/assets/775c17d5-6640-42ea-940f-1a6e32832e73" />
<img width="1917" height="792" alt="image" src="https://github.com/user-attachments/assets/f25baf16-bbc6-408d-a340-370d1ad94b22" />

After that, I began routing pin 4 and 5 (CHIP_PU and GPIO0)'s pull-up resistors and buttons. I used vias since I couldn't give up space (I need it for the microphone traces next to it!) to stay on the top layer.

<img width="1917" height="788" alt="image" src="https://github.com/user-attachments/assets/912334e0-367b-4636-8850-2104db995da9" />

Surprisingly, there still was not enough space for dedicated GND vias for every part, so I had to compromise and share GND vias with the microphone.

<img width="1917" height="782" alt="image" src="https://github.com/user-attachments/assets/d1193af7-50a0-4dbb-9564-a33ac3b9868a" />

I couldn't believe how far I ended up placing the decoupling capacitor for the CHIP_PU (enable) button! Fortunately, it was only a power-on timing delay capacitor.

<img width="1917" height="783" alt="image" src="https://github.com/user-attachments/assets/bece7367-295d-4594-a12e-0877734d0371" />
<img width="1917" height="787" alt="image" src="https://github.com/user-attachments/assets/767496b8-a5d9-48fd-8291-07f168ace357" />

After making space for a single via above where the three passives intersected ($1N27, R_LED, GND nets), it still did not pass the design rule clearances.

<img width="1917" height="792" alt="image" src="https://github.com/user-attachments/assets/cff32a30-2d4f-4a24-a99d-fab0af80256e" />

In order to make more room, I moved the decoupling capacitors up.

<img width="1917" height="792" alt="image" src="https://github.com/user-attachments/assets/f0c89233-48ec-4c97-ac54-61bb6435d10c" />

Now, I'm sure I have enough space for one via.

<img width="1917" height="788" alt="image" src="https://github.com/user-attachments/assets/c93ebb1e-4fa9-45c4-b972-bf4b249ffe47" />
<img width="1917" height="790" alt="image" src="https://github.com/user-attachments/assets/179ed879-9afd-4a3b-b4f8-1316e63afb6d" />

With all the vias I had placed, there was not much freedom in connecting traces on the bottom layer!

<img width="1917" height="795" alt="image" src="https://github.com/user-attachments/assets/a842412c-f358-48b7-bce7-41472a1ca38f" />

**Total time spent: 2.6 hours**

---

# Log 12: 11.22.2026 - Completed Routing PCB

Timelapse <a href="https://lapse.hackclub.com/timelapse/G1B7HKJc6Uge">link</a>.

I continued routing the rest of the decoupling capacitors around the MCU.

<img width="1918" height="798" alt="image" src="https://github.com/user-attachments/assets/8f7e46e9-92e1-428e-b754-72241a57ed74" />
<img width="1918" height="797" alt="image" src="https://github.com/user-attachments/assets/36a238e9-84e1-412e-a93a-bfbfbe04b5f1" />

Then, I began to work on the peripherals, including the microphone, cryptographic chip, and the LED.

<img width="1918" height="801" alt="image" src="https://github.com/user-attachments/assets/44974d00-b7a7-4d47-b952-4ea745fab185" />

Since it was a compact board, I tried my best to keep my trace design rules simple. Mainly, I kept all the data lines at 0.127 mm wide, which I formatted under the "tiny" net class.

<img width="1918" height="796" alt="image" src="https://github.com/user-attachments/assets/251e256d-eb5f-4e5e-b180-f82e8795977e" />

I easily routed the 3V3 connection for the microphone's decoupling capacitor, but I realized that I could not easily squeeze in a 3V3 via to connect to the main power line.

<img width="1918" height="801" alt="image" src="https://github.com/user-attachments/assets/4dc77e74-cdd5-4986-9011-71b13afe9264" />

Thus, I needed to move the passives again to make some room!

<img width="1918" height="795" alt="image" src="https://github.com/user-attachments/assets/d291c5d1-9ac0-4f05-b71c-1399031ea56d" />

I wanted to keep all the series resistors for my RGB LED together, but each of them needed more vias to connect to the MCU, which would have taken even more space that I did not have in that corner.

<img width="1918" height="796" alt="image" src="https://github.com/user-attachments/assets/82bc3f6a-511c-4e9b-b908-0390ed399ab9" />

I looked around the board to see if there was any more space I could fit a tiny resistor, and I found an opening near the main 3V3 power supply!

<img width="1918" height="796" alt="image" src="https://github.com/user-attachments/assets/532b8253-ad8f-4967-9486-c4a8f01637bf" />

It fit very well, so I rerouted the 3V3 LDO to meet clearance rules.

<img width="1918" height="792" alt="image" src="https://github.com/user-attachments/assets/8b760e99-b6b5-4271-87fd-544a7d1fa227" />

I wanted to fit another GND via here since I shared too many GND connections, so I tried to move the pull-up resistor ($1N27 net) via to the side.

<img width="1918" height="797" alt="image" src="https://github.com/user-attachments/assets/8e268a2f-48b5-4a24-bba7-7f60a46b71d5" />
<img width="1918" height="792" alt="image" src="https://github.com/user-attachments/assets/0e304bbe-5fc1-49de-9a6b-a98f7e785846" />

After that, I finally placed that 3V3 via for the microphone above the LED.

<img width="1918" height="793" alt="image" src="https://github.com/user-attachments/assets/cef71c4d-0ec2-4dd0-9af2-5952652b681d" />

I then needed to route the 100k pull-down resistor for the SD_MIC connection of the microphone. However, I realized that I would need to route on the 3rd layer (Inner 2) of the PCB since I did not have any more room on the 4th (bottom) layer. Obviously, I tried my best to minimize the length of traces on that layer by switching back to the 4th layer wherever I had space.

<img width="1918" height="798" alt="image" src="https://github.com/user-attachments/assets/5115226a-93e3-4b78-b7b7-bde04315ae67" />
<img width="1918" height="800" alt="image" src="https://github.com/user-attachments/assets/7175a69d-ab31-4fac-8f4b-20b6473482fc" />

There wasn't enough space for more layer switching with vias (since I also had to save room for other data connections near the MCU pins), so I decided to just stick with the 3rd layer trace.

<img width="1918" height="793" alt="image" src="https://github.com/user-attachments/assets/c3bd8a00-94a1-4b22-a472-c574bc6e9ef1" />
<img width="1918" height="797" alt="image" src="https://github.com/user-attachments/assets/df9723e7-5084-46e6-9ebd-cc1f8fffc468" />

I ended up moving traces around to make room for my SDA/SCL lines (which were right next to the microphone lines).

<img width="1918" height="801" alt="image" src="https://github.com/user-attachments/assets/55edc082-9357-43de-84e9-19f54426240a" />
<img width="1918" height="796" alt="image" src="https://github.com/user-attachments/assets/2f75a7ad-435c-43e4-bdbe-a1cebd74f506" />
<img width="1918" height="798" alt="image" src="https://github.com/user-attachments/assets/669c357e-2311-4cdf-b0a7-9dcfb2ef5370" />

I used way too many vias near the MCU pins, so I did not have any more room for 3 more vias for the RGB LED lines. As a result, I decided to switch to a simple single color LED, so I could use only one via.

<img width="1918" height="791" alt="image" src="https://github.com/user-attachments/assets/dbf68fd7-d16c-487f-9fb2-16d16d47a682" />

Fortunately, it fit well in the corner!

<img width="1918" height="796" alt="image" src="https://github.com/user-attachments/assets/f4fe3672-d523-4b71-86e0-05e6366d6da1" />

After that, I began placing the GND vias for the main exposed pad for the ESP32 MCU. It was a bit tricky since the entire chip was already rotated 45 degrees, so I had to calculate exact lengths to place them from the middle via.

<img width="1917" height="798" alt="image" src="https://github.com/user-attachments/assets/86ceb03b-3293-4ef2-bb9f-b86a0ace4436" />
<img width="1917" height="798" alt="image" src="https://github.com/user-attachments/assets/c8fcb765-f5fa-429f-8e54-d7620219ff0a" />
<img width="1918" height="796" alt="image" src="https://github.com/user-attachments/assets/0fa6bc4f-50dd-4cd3-bf72-c812f3edaea7" />
<img width="1918" height="795" alt="image" src="https://github.com/user-attachments/assets/175f8ceb-a304-495d-8ed2-1a01b783dac1" />

For the main 3V3 power lines, I decided to simply branch them out with 0.4 mm thick traces rather than using an entire plane copper pour since I wanted to also do a GND pour on the 3rd layer as well.

<img width="1918" height="795" alt="image" src="https://github.com/user-attachments/assets/74236eeb-021c-4435-8687-f90aecad067d" />
<img width="1918" height="796" alt="image" src="https://github.com/user-attachments/assets/260027f4-1dc0-40c2-8dc2-388b25efc0c5" />

Finally, I added a GND copper pour on the 2nd and 3rd layers!

<img width="1918" height="798" alt="image" src="https://github.com/user-attachments/assets/9f485144-0905-426d-82eb-fefff27146a9" />
<img width="1918" height="801" alt="image" src="https://github.com/user-attachments/assets/a9452c7f-06ba-4ad2-b150-7695fdf6ac67" />

The PCB is finished!

<img width="1918" height="795" alt="image" src="https://github.com/user-attachments/assets/0a78b702-777b-4cb7-b2cb-c2f4f1e40c8a" />

**Total time spent: 5.3 hours**

---

# Log 13: 11.24.2026 - Validating PCB + Starting GitHub Repo

Timelapse <a href="https://lapse.hackclub.com/timelapse/hVb7ICQZ5EcF">link</a>.

Since I finished routing all the traces, I just needed to quickly check my work.

<img width="1810" height="1048" alt="image" src="https://github.com/user-attachments/assets/5d7dc68f-df20-4c3a-8326-a88cb39c5774" />

I manually went through each connection and part number, especially the decoupling capacitors on the MCU, because the nets on the PCB editor all showed the same "+3V3" net and "GND". That meant I could have accidentally swapped a capacitor, and the Design Rule Checker would not have flagged that.

<img width="1816" height="1031" alt="image" src="https://github.com/user-attachments/assets/ef1805ba-2e9f-4082-b5e2-ff4d7d1fda55" />

After checking that the PCB matched the schematics, I ran the Design Rule Checker. Fortunately, this time, I had only 2 errors, and they were simply about the length matching for USB-A data lines (90 ohms differential pair).

<img width="1812" height="1041" alt="image" src="https://github.com/user-attachments/assets/5f16c92f-4d8d-40ff-a29a-8403325c3f78" />

The total mismatch was only about 2 mm, which I believe is fine for the ESP32-S3. It uses USB 2.0 Full-Speed at 12 Mbps, which meant I had some leniency in routing the USB data lines.

After that, I began fixing the silkscreen, which is currently a huge mess with all the labels jumbled on top of each other.

<img width="1811" height="1047" alt="image" src="https://github.com/user-attachments/assets/fca51f24-9e6a-422d-94b5-5b8086c65cee" />

I ended up hiding the labels for the resistors, capacitors, and other passives by switching them to the document layer. There was not enough room on the silkscreen layer.

<img width="1813" height="1048" alt="image" src="https://github.com/user-attachments/assets/0d79845e-1ec6-4cab-8e04-9cd63122ba59" />

Obviously, I kept the IC labels.

<img width="1817" height="1043" alt="image" src="https://github.com/user-attachments/assets/051109fb-1c93-41ed-b830-b6516604b4f3" />

I then changed the switch labels to their respective functions (Enable and Boot), so I know what each does when I program the dongle later.

<img width="1816" height="1043" alt="image" src="https://github.com/user-attachments/assets/0ae00329-4eef-47f3-b7dc-7f701a98c408" />

I tried finding a place to put my signature, but there were too many vias (even on the back layer) that practically covered up most of the text!

<img width="1815" height="1038" alt="image" src="https://github.com/user-attachments/assets/918a3cc6-9f88-45f1-953a-3c764530e6f0" />

Finally finished with the PCB, I began to export the fabrication files (Gerber files, CPL placement files, and BOM) to host on GitHub.

<img width="1813" height="1032" alt="image" src="https://github.com/user-attachments/assets/149d73b0-9e95-4172-a2b1-f79201097a65" />
<img width="1817" height="1036" alt="image" src="https://github.com/user-attachments/assets/ed1ce7d7-28ce-4b69-972a-bcc9b77196f1" />
<img width="1813" height="1042" alt="image" src="https://github.com/user-attachments/assets/bca2af11-175b-40de-82e0-5a6a9aafb475" />

I began to import my screenshots and images for the PCB and schematics for EchoKey.

<img width="1817" height="1042" alt="image" src="https://github.com/user-attachments/assets/039433e0-017a-431f-a837-5cbb70188b1d" />

**Total time spent: 1.9 hours**

---

# Log 14: 11.25.2026 - CAD Case!

Timelapse <a href="https://lapse.hackclub.com/timelapse/rvWhTy8MaKRQ">link</a>.

Today, I started working on my CAD case! To begin, I imported the STEP file of my PCB.

<img width="1810" height="1043" alt="image" src="https://github.com/user-attachments/assets/5929e896-462b-44a8-8cb1-7e6ed7f0257c" />
<img width="1810" height="1042" alt="image" src="https://github.com/user-attachments/assets/1255f7d6-a7cf-466c-b7a4-ea94cecdab24" />

As I edited in context of the PCB, I used the PCB border to create the bottom side of my case. I then removed a tiny ledge for the USB-A connector.

<img width="1811" height="1042" alt="image" src="https://github.com/user-attachments/assets/41f75dd3-bb4e-4c7e-8dd2-bfff186962cc" />

In order to make the case walls, I tried to create sketches for each edge, but that took too long.

<img width="1813" height="1040" alt="image" src="https://github.com/user-attachments/assets/6596cca7-56c4-4405-af2f-349669f1bd2f" />

So, I decided to simply create a large box over the PCB and then use its border to extrude remove the outline to get a perfect fit for the case walls.

<img width="1811" height="1042" alt="image" src="https://github.com/user-attachments/assets/a4910ef1-fa84-45d9-92cf-5f36ec928737" />
<img width="1810" height="1052" alt="image" src="https://github.com/user-attachments/assets/a965f38c-bf35-47c2-b56a-f33488b4c3bc" />

I then extruded the top layer for my case.

<img width="1811" height="1048" alt="image" src="https://github.com/user-attachments/assets/cc0af7d0-6017-47e8-adf6-a8ae6aeb381a" />

Now, I needed to adapt the top layer of my case so that users could easily press the buttons. I was going to create dedicated buttons and holes in the top case, but that would have added extra Z height. Instead, I decided that the top case could feature a built-in button!

<img width="1807" height="1048" alt="image" src="https://github.com/user-attachments/assets/c3f9a5da-3159-46e6-9b87-f39ea5bb1668" />

To do this, I made a big box, which I would combine with the top case.

<img width="1811" height="1056" alt="image" src="https://github.com/user-attachments/assets/68326054-9c9b-49e4-8beb-5aed30da3890" />

With some extrusions and removes, I created three gaps in the top case.

<img width="1810" height="1040" alt="image" src="https://github.com/user-attachments/assets/187884a3-1afd-4ae6-9751-70b8c300885e" />

Now, I had a built-in button flap.

<img width="1815" height="1038" alt="image" src="https://github.com/user-attachments/assets/e2d8a2b1-d03f-48ed-ad1c-27874db9ca72" />

For the button to easily press, I added button pads.

<img width="1815" height="1047" alt="image" src="https://github.com/user-attachments/assets/bbe8154a-ab37-4476-8e31-f1e82226febd" />

However, since the button was on a 1 mm thick hinge, I didn't think it would easily bend without snapping, so I decided to use use a cylinder to cut a little into the hinge for more flexibility.

<img width="1811" height="1043" alt="image" src="https://github.com/user-attachments/assets/2323421d-cd14-41b9-9c71-f889e16b641a" />
<img width="1808" height="1047" alt="image" src="https://github.com/user-attachments/assets/2c17c41a-6917-4c09-b87f-f653bbd0adcb" />
<img width="1821" height="1048" alt="image" src="https://github.com/user-attachments/assets/bd37d192-d62c-4432-b975-5e45b60d0c2e" />

After that, I quickly made interlocking tabs so that the top and bottom cases could snap on together without taking up too much space.

<img width="1812" height="1051" alt="image" src="https://github.com/user-attachments/assets/0020f667-ed7c-4e86-8ae8-5760995669e5" />

I realized that having a single button flap on the top case was misleading since there were actually two buttons. Thus, I decided to add indented markers.

<img width="1808" height="1047" alt="image" src="https://github.com/user-attachments/assets/16d95c78-6e4b-486d-b17a-d83188392fc6" />

The microphone also needed holes on the bottom of the case for sound to pass through, so I created grills.

<img width="1815" height="1048" alt="image" src="https://github.com/user-attachments/assets/6300025c-4233-4165-98d8-501ca9f22b95" />

While I planned to create grills throughout the entire bottom case, it did not look appealing, so I included it only for a small section.

<img width="1810" height="1046" alt="image" src="https://github.com/user-attachments/assets/0f9eccc1-d5ec-4383-9cfc-bc9560cd16d6" />

I wanted to add text labels for the individual buttons, but the text function was difficult to use.

<img width="1817" height="1048" alt="image" src="https://github.com/user-attachments/assets/1524a6da-49e1-4ada-945c-437e9bc798ec" />

Moreover, it most likely would not print well as the size of my dongle was already small (around 18 mm x 30 mm). Thus, I switched to shape indicators!

<img width="1808" height="1045" alt="image" src="https://github.com/user-attachments/assets/73de0409-6663-4018-884a-2cff4a5ce1e1" />

Finally, I was finished with the CAD case! I began to include images inside my README.md file.

<img width="1812" height="1038" alt="image" src="https://github.com/user-attachments/assets/41566124-bd24-4df2-81b6-ebbcfc50fa15" />

I then exported the 3D model files into my GitHub repository.

<img width="1805" height="1048" alt="image" src="https://github.com/user-attachments/assets/cf5fcd24-a943-42aa-bd0c-3bdf17c12c4b" />

**Total time spent: 4 hours**

---

# Log 15: 11.26.2026 - GitHub Work + Fabrication Preparation

Timelapse <a href="https://lapse.hackclub.com/timelapse/lYa3U-3EV9-8">link</a>.

Today, I continued working on my GitHub repository. I went to LCSC to extract my BOM and pricing data.

<img width="1822" height="1042" alt="image" src="https://github.com/user-attachments/assets/318ebede-4f28-4636-918f-ebbec11811e7" />

The site gave me a spreadsheet, but I still needed to edit it to clean up the information.

<img width="1815" height="1040" alt="image" src="https://github.com/user-attachments/assets/f9c6049f-347f-488d-a0f5-c70c0eff82ea" />

After that, I put the table into my README.md file.

<img width="1811" height="1042" alt="image" src="https://github.com/user-attachments/assets/607cd9a0-fb01-443e-9ee1-6c83ca69a1d7" />

Unfortunately, it did not transfer the links, so I had to go in and manually input them from LCSC.

<img width="1805" height="1047" alt="image" src="https://github.com/user-attachments/assets/2fa2dad2-74e2-4209-95f9-74708528fcfc" />

Then, I began working on the introduction and features sections for EchoKey.

<img width="1821" height="1040" alt="image" src="https://github.com/user-attachments/assets/effcdfb4-fa2a-4a6a-ad82-2d5c3e335118" />

Now, I needed to check the pricing for fabricating my project. I headed to the JLCPCB quote page to upload my Gerber files.

<img width="1815" height="1050" alt="image" src="https://github.com/user-attachments/assets/0a196061-a6d2-4156-96c7-91873dd2127c" />
<img width="1808" height="1050" alt="image" src="https://github.com/user-attachments/assets/93b68f5a-e88c-4b16-9207-655057f80c96" />

I also made sure that the layer stackup was correctly configured for my 4 layered board.

<img width="1815" height="1051" alt="image" src="https://github.com/user-attachments/assets/5e530020-5e1c-4ff6-b3e2-aab3850fb27b" />

When I got to the component placement page, all the components except one were in the right place. It was a little shocking to see how far off the microphone was.

<img width="1815" height="1036" alt="image" src="https://github.com/user-attachments/assets/c0fc71a7-91d2-4892-83fc-41a8ff67b8cc" />
<img width="1811" height="1055" alt="image" src="https://github.com/user-attachments/assets/7e26a68a-cbf0-49e5-b17c-0d5be6e6eb44" />

It was quite difficult to figure out where the microphone belonged exactly since the pads underneath needed to align correctly. The placement was especially sensitive since the microphone needed a 0.5 mm diameter hole in a precise location in the PCB. If the microphone's hole was misaligned, the recording quality might be heavily affected.

<img width="1811" height="1046" alt="image" src="https://github.com/user-attachments/assets/f1bfad47-d095-4e84-b6a6-e37e16ccf4bb" />

I had intentionally chosen basic parts to minimize costs, but in the end, the PCB and PCBA still cost over a hundred dollars!

<img width="1811" height="1043" alt="image" src="https://github.com/user-attachments/assets/d4107f92-a63d-454f-bdb1-ab08c5a6706c" />

Even more concerning was that the 2D and 3D preview both did not show the microphone hole on the PCB!!! There had to be a hole drilled there, and I was wondering what went wrong. I checked the Gerber files with JLCDFM.

<img width="1812" height="1038" alt="image" src="https://github.com/user-attachments/assets/217ad4e4-826a-47f3-86fa-26c674c5f102" />

Interestingly, the Gerber view proved that there were instructions for a hole to be drilled for the microphone!

<img width="1817" height="1045" alt="image" src="https://github.com/user-attachments/assets/e4e4d6c3-57ab-42c0-a6ea-080fb8fdf654" />

Thus, I concluded that it must have been an error with the 2D/3D preview rendering system, so is still fine to print.

**Total time spent: 2.6 hours**

---

# Log 16: 11.27.2026 - Firmware!

Time tracked with Hackatime.

Today, I began working on the firmware for EchoKey. I had originally planned to manually train a model for voice recognition, but with some extra research, I realized that Espressif already developed ESP-SR, which is its own official voice recognition framework. Thus, I wanted to test that out first.

<img width="1892" height="1023" alt="image" src="https://github.com/user-attachments/assets/b7427331-da31-4b87-a7e8-a370cb7ccf69" />

I had originally wanted the dongle to continuously listen for any voice command and then check every single coded command in order to find the right one to execute. However, that would have used up a lot of processing power especially when the dongle was idle. ESP-SR had neat features like WakeNet, which wakes the device when it hears a certain word or phrase. This saves a lot of power as EchoKey is now only listening to one thing when idle. Accordingly, I set up the WakeNet framework in my main firmware.

<img width="1028" height="107" alt="image" src="https://github.com/user-attachments/assets/1446783d-470d-4d4a-8305-a0bf91af90f3" />

However, after EchoKey hears the wake word, I needed it to then listen for the specific voice command. In order to do this, I could use ESP-SR's MultiNet framework to recognize commands (up to 200)! Yet, since the MCU I'm using has limited specs (4 MB of Flash and 2 MB of PSRAM), it cannot easily hold both models. Thus, I needed to use a smaller version of the MultiNet model, specifically the 8 bit quantization version. I configured this setting in the sdkconfig.defaults file.

<img width="1441" height="27" alt="image" src="https://github.com/user-attachments/assets/659ad833-4b21-465f-99e6-c23de3d672a8" />

With that, I configured EchoKey to use WakeNet9, which listens for the wake command "Hi, ESP."

<img width="1447" height="27" alt="image" src="https://github.com/user-attachments/assets/294eb225-ff87-4d61-84bf-b092a51643dc" />

In order to make sure that my dongle could communicate with the host device via the USB-A, I had to set it up. I decided to enable the TinyUSB stack for HID functionality as well, so I could send macros.

<img width="1445" height="28" alt="image" src="https://github.com/user-attachments/assets/5f785a12-f56d-49a2-af8d-23a3b4236069" />

A neat thing about ESP-SR is that I could simply add more voice commands with only a few extra lines of code. You literally just add the voice command it should listen for and then use an if-else-then framework so the dongle can decide what macros to send.

<img width="1436" height="127" alt="image" src="https://github.com/user-attachments/assets/94388f18-d473-4c86-8fe7-4b154db16a19" />
<img width="1443" height="231" alt="image" src="https://github.com/user-attachments/assets/0f117e2d-7f9f-4e0d-a5cd-85ebc7e3d838" />

I included two different types of outputs for the dongle: macro keys and text. This is useful because it opens up the possibility for credential logins for sites and other automated texts along side useful macros.

<img width="1435" height="532" alt="image" src="https://github.com/user-attachments/assets/dcf7d027-ab88-4b0f-9b9b-3efcbfaafa7f" />

I can't wait to begin fabricating EchoKey!

**Total time spent: 2.3 hours**

---
