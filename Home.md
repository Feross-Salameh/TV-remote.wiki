# Initial Idea
What I wanted to do was to be able to walk into my house, tap a button on my phone, and have the speakers turn on, playing playing Pandora, or turn on the TV and pop up Netflix. So far that's the basic idea. A few things need to happen for this to become a reality:

Client-side App for Android/Windows/IOS, possibly with home screen widgets. I still haven't figured out what IDE I will use to make this happen, but the language I will use is java(probably).

Server-side service running on a local computer, video connected to TV/receiver. This will be in VS 2015 using C#.

Micro-controller taking/sending IR commands to various devices, with attached IR transmitter, possibly also a IR receiver. I will be using the [Arduino Uno](https://www.arduino.cc/en/Main/ArduinoBoardUno), with the Arduino software IDE using C++. This was to be another MC (freescale freedom kl25z) but I was having a lot of difficulty finding the proper drivers for this product, so I decided to go with more standardized hardware. With the new Arduino board, I am using the  [IR Communication Library ](https://github.com/z3t0/Arduino-IRremote) as well. 

# Other thoughts
For communication between client/server, I will be using the networking library ZMQ and will transfer data in JSON packets. ZMQ is a cross platform networking library that has bindings for most languages, including Java, C#, and C++.

Communication between the server/micro-controller is serial via USB connection, using windows serial port programming as a protocol, this has the possibility to change with new research or dependencies found along the way. 




