We have a spare part for this component.  It  is in the office, but not wired with the correct connector for our machine.  At some point I'm going to have to wire it up and test it so we know it is good to go as a drop-in replacement.  It makes about 50kV at around 30mA to excite the gas in the laser tube and make it lase.

There are a pair of interlock pins on the HVPS that are intended to go to the flow-switch to keep the power supply from firing if the water is not flowing.  We lost a tube when a flow-switch failed to interlock and we fired the tube dry.  A smarter implementation of this interlock would have some sort of PLC-like device controlling the interlock function via a relay, and also reading the flow switch and controlling another relay to drive the pump.

Been a while since I did any ladder logic, but here is what a simple controller using a variable to count the time a pump has been running (pumprunning), another boolean variable to detect a fault condition (defaulting to 0 and false respectively), an output relay for a lamp to indicate that something has gone wrong, another output relay to actually interlock the machine, and a reset button.  We'd default the relays to off, treat the flow switch as an input and get the following:

     |--[/FLOW]---------------------------(STARTPUMP)---|
     |--[PUMPRUNNING > 0]-----[/FLOW]----------(FAULT)--|
     |--[PUMPRUNNING > 20s]---[/FAULT]-----(INTERLOCK)--|
     |--[currentDraw > 16mA]-------------------(FAULT)--|
     |                                                  |
     |--+-[FAULT]-+-----------(FAULTLAMP)------(FAULT)--|
         |        |
         +[/RESET]+


We could extend this logic as needed to add other desirable features.  But in the basic case, it catches startup with a flow switch that is jammed ON, failure of flow during operation, and too much current draw.  Any of these conditions would trip the FAULT variable, and refuse to start the machine until you clear the fault condition and actuate the reset switch to indicate all-clear to the PLC.