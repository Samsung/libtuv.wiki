While making libtuv run on mbed, these are the tweaks that I am trying, not knowing much about mbed...

##### High resolution time

`Timer` runs in nano seconds but overflows in about 30 minutes. Try use accumulation value of timer every `uv__hrtime` call.

##### Pipe

hum...
