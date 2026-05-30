Project Overview
A dual-direction scrolling text display using a 16x2 I2C LCD screen, demonstrating two independent scrolling animations on the same display.

Hardware Requirements
Arduino Nano (or any Arduino with I2C)

16x2 I2C LCD (address 0x27)

I2C connections (SDA, SCL, VCC, GND)

Software Dependencies
LiquidCrystal_I2C library

Wire library (built-in)

How It Works
Display Messages
Top row:  Hello World!  (scrolling left-to-right)

Bottom row:  Arduino Nano I2C  (scrolling right-to-left)

Scroll Mechanism
Top row: Uses topPos counter that increments, creating left-to-right scrolling illusion

Bottom row: Uses bottomPos counter that decrements, creating right-to-left scrolling illusion

Each loop rewrites both rows entirely (no lcd.clear() for smoothness)

Extra spaces in message strings ensure seamless wrap-around

Key Technical Details
I2C speed: 100kHz (standard, reliable)

Scroll speed: 600ms delay between updates

Scrolling technique: Circular buffer (modulo operator) on pre-padded strings


What You Should Know
No lcd.clear() - This prevents flickering but means old characters aren't explicitly erased (the full rewrite handles this)

String padding: Extra spaces allow smooth transition when text wraps

Position tracking: Top moves forward, bottom moves backward through string indices

Potential Improvements
Adjust delay(600) value to change scrolling speed

Modify message strings (ensure sufficient trailing spaces)

Change I2C address if your LCD uses different address (check with I2C scanner)

Output Example
You'll see the top line moving left while the bottom line moves right, creating a visually interesting split-screen scrolling effect.

