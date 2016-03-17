# Initial Idea:
What I wanted to do was to be able to walk into my house, tap a button on my phone, and have the speakers turn on, playing playing Pandora, or turn on the TV and pop up Netflix. So far that's the basic idea. A few things need to happen for this to become a reality:

Client-side App for Android/Windows/IOS, possibly with home screen widgets.
Server-side service running on a local computer, video connected to TV/receiver.
Micro-controller taking/sending IR commands to various devices, with attached IR transmitter, possibly also a IR receiver.

# Other thoughts
The languages will be Java for Android, C# for server-side process, and C/C++ for micro-controller. 

For communication between client/server, I will be using the networking library ZMQ and will transfer data in JSON packets. ZMQ is a cross platform networking library that has bindings for most languages, including Java, C#, and C++.






