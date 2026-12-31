# MacOS-Style Custom Keyboard
Made by Mohammad Bin Usama

So, I work on a MacBook and I really wanted to get a keyboard, but not one of those HP black way-too-clicky ones. I decided to make my own, and when I saw that Hack Club opened Fabricate, I saw the perfect opportunity.
This keyboard has a custom layout (cool, right?) with a custom case and custom keycaps (even cooler). It will have custom RGB effects (getting cooler by the sentence), and for control, will have a rotary encoder with a 2.23" OLED display (dunno if this can get any cooler).

# Features
99-Key Compact custom layout

Runs on 4,000 mA LiPo battery, rechargable by built-in USB-C port

Uses rotary encoder with OLED to control brightness, volume, and RGB status.

# Design
I started with the PCB (obviously) which honestly wasn't all that hard. The only actually annoying part would be the routing, but I used a KiCAD plugin called FreeRouting that autoroutes all the wires for me. It saved so much time!
<img width="1134" height="452" alt="image" src="https://github.com/user-attachments/assets/6c3608f0-0ddd-4fca-9cb6-a145662354b0" />

Next, I went on to export the PCB as a .STEP and load it into Fusion. There, I started by making a switch plate, and now I am finishing off the top and bottom cases. I have already also completed the custom keycaps (nevermind it did just get cooler). Note: The last image is very much subject to change

<img width="923" height="554" alt="image" src="https://github.com/user-attachments/assets/0ec37e32-12e8-4db7-a8c1-b579fbec9e9c" />
<img width="769" height="299" alt="image" src="https://github.com/user-attachments/assets/6710b109-0eab-4f67-b37b-7f36bd967f1c" />
<img width="696" height="479" alt="image" src="https://github.com/user-attachments/assets/88cdc212-1835-4f41-ae58-448ed12dfbda" />

Lastly, I finished compiling the firmware. Waiting for approval now!
