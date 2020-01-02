### The FrSky x8r reciever

The FrSky x8r reciever contains 8 traditional pwm-like signals with a period of 18 millisecond (~55.6 Hz) with an on-time (3.3 V) that varies between 1 and 2 milliseconds (duty cycle between ~5.56% and ~11.1%). SBUS is an alternative to using the PWM ports. The reciever also holds RSSI capability to measure the received signal strength and a smart port for telemetry

## SBUS

the FrSky SBUS allows for 16 channel use through a single signal wire which is obviously to prefer for a circuit with a limited number of IO ports. SBUS is an inverted USART protocol with a baud rate of 100000. Each frame consist of 25 bytes of data that is transmitted in a period of roughly 3 milliseconds. Every 9 milliseconds, a frame begins to transmit. I have read (but not confirmed) that if 16 channels are used, channels 1-8 and 9-16 are only updated in every other frame leading to the same transfer rate as when using the PWM ports

[[figures/sbus_frames.jpg|width=450px|float|align=left|alt=huehue]][[figures/sbus_packets.jpg|width=443px|float|align=right|alt=huehue]]