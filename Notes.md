* Serial communication:
    * 10473 baud (which is a divisor of 11 on 115200), 8 data bits, 1 stop bit, no parity
    * DOSBox default settings will not work for serial communication - EMSAN1.EXE used fixed retry loops that will time-out before DOSBox can move an incoming bytes from the IP stack into the serial receive buffer. Set cycles=1000, and set up the port for TCP comms:
        * serial1=nullmodem server:127.0.0.1 port:5555 transparent:1
    * Every byte received from the ECU must be converted to its two's-complement to get the actual value.

* Telemetry/diagnostics:
    * Tester sends `02`
    * ECU responds with negation of cmd byte (`FD`), followed by a 68-byte frame, followed by a complement byte to force an 8-bit checksum of FF.

* Read mem:
    * Tester sends `03` `addr_hi` `addr_lo` `bytecount_hi` `bytecount lo`
    * ECU responds with an echo of each byte as they are sent, followed by all the bytes requested from memory. The SW appears to expect a checksum complement byte to follow the payload, but only if the previously read location of FFDEh contained a value GTE 36h.

* Write mem:
    * Tester sends `08` `address_hi` `address_lo` `value`
    * ECU responds with negation of each byte in turn, followed by an extra 0xF0 at the end

* ECU memory locations
    * 0003: Speed sensor, bit 0 clear == low, bit 0 set == high
    * 0015: Synch sensor, bit 0 clear == low, bit 0 set == high
    * 0066-0067: 16-bit throttle pot voltage, 0000 == 0 mV, FFFF == 5005 mV
    * 00F0: Fault codes
        * Bit 3: Road speed input
        * Bit 2: Idle speed valve
        * Bit 1: Air conditioning relay drive
        * Bit 0: Fan relay drive
    * 00F1: Fault codes
        * Bit 7: B-Bank boost control valve
        * Bit 6: A-Bank pressure fault
        * Bit 5: B-Bank pressure fault
        * Bit 4: Pressure imbalance between banks
    * 1086: Fault codes
        * Bit 3: Road speed input
        * Bit 2: Idle speed valve
        * Bit 1: Air conditioning relay drive
        * Bit 0: Fan relay drive
    * 1087: Fault codes
        * Bit 7: B-Bank boost control valve
        * Bit 6: A-Bank pressure fault
        * Bit 5: B-Bank pressure fault
        * Bit 4: Pressure imbalance between banks
    * 108B: Zero when no faults are present; nonzero when faults are present
    * 109E: Write AA to save trim value
    * A002: 13 bytes of "data identification". The first 10 bytes are interpreted as ASCII, and the last three as a three numeric values (which are displayed hyphen-separated in the SW). Immediately followed by 78 bytes of "additional information" in ASCII.
    * FFD7: 13 bytes of "program identification". Same format as the "data identification" at A002.

* Data frame locations
    * 00-01: Throttle pot, 0.078125 mV per LSB (total range: 0 to 5119.9 mV)
    * 02: A-Bank manifold depression. mBar = ((val * 5.7645) + 100) / 0.750062
    * 03: Coolant temperature, <0C == short circuit, >FC == open circuit, use transfer function for other values
    * 04: A-Bank air temperature, <0C == short circuit, >FC == open circuit, use transfer function for other values
    * 05: B-Bank air temperature, <0C == short circuit, >FC == open circuit, use transfer function for other values
    * 0A: Battery voltage, 00 == 0.0V, FF = 24.0V
    * 0D-0E: Engine speed pulsewidth? (Divide into 2000000?)
    * 13-14: 16-bit A-bank injector opening time, 1 uS per LSB
    * 1B-1C: Purge flow. Percentage = (value / 25600) * 100
    * 20: Trigger disc status
        * All bits clear: Speed/synch OK
        * Bit 0 set: Synch pulse every speed pulse
        * Bit 1 set: No synch pulses
    * 21: Outputs
        * Bit 4: Purge flow (fitted if set)
        * Bit 5: Fan enabled
        * Bit 6: Air conditioning enabled
    * 22: Setting bit 7 (0x80) causes the engine speed to appear as "STOPPED", the ignition advance fields to be populated (with 0 deg for now), and the Trigger Disc Status to be blank.
    * 23: A-Bank lambda sensor voltage, 00 == 0.0V, FF == 5.0V
    * 24: B-Bank lambda sensor voltage, 00 == 0.0V, FF == 5.0V
    * 27: Road speed (MPH)
    * 29: B-Bank manifold depression, mBar = ((val * 5.7645) + 100) / 0.750062
    * 2D-2E: B-Bank ignition advance, 0000 == 40.0 deg, 0080 == 34.2 deg, 0180 == 22.5 deg, 
    * 30-31: 16-bit B-bank injector opening time, 1 uS per LSB
    * 32: A-Bank boost valve mark/space
    * 33: B-Bank boost valve mark/space
    * 3C: Idle speed valve status, 00 == enabled, nonzero == disabled
    * 3F-41: Engine speed (TODO: determine format)

### Temperature transfer function for degrees C:
```math
\frac{3543}{\ln\left(\frac{\frac{\left(x\cdot1.2\right)}{\left(256-x\right)}}{2.5}\right)+12.09215}-273
```
