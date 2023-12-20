It’s bound to happen. You type in a command and the TS Pico or your TS 2068 throws up its digital hands and says “what the heck?”

While we’ve tried to make the TS Pico as bulletproof as possible, it’s a community project and we’re still learning.

If you encounter an error message, try the directory command to see if the TS Pico is still fully there:

**LOAD “tpi:dir”**

If you get a response, chances are you can just keep going.

If not, try: 

**SAVE “tpi:close” **

If it takes a long time to respond, the watchdog timer in the TS Pico is waiting and will eventually do a soft reset. It’ll clear some internal variables and try to get back to a usable state.

We can’t guarantee that always works, so next try the TS Reset button. It pulls the RESET line on the Z80 down, causing a restart of the computer. You’ll see the three copyright messages and you should be able to continue.

And if that doesn’t work, turn your computer off and back on. That will definitely clear any issues and restore everything back to working order.