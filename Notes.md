* Serial communication:
    * 10473 baud (which is a divisor of 11 on 115200), 8 data bits, 1 stop bit, no parity
    * DOSBox default settings will not work for serial communication - EMSAN1.EXE used fixed retry loops that will time-out before DOSBox can move an incoming bytes from the IP stack into the serial receive buffer. Set cycles=1000, and set up the port for TCP comms:
        * serial1=nullmodem server:127.0.0.1 port:5555 transparent:1

* Telemetry/diagnostics:
    * Tester sends `02`
    * ECU responds with negation of cmd byte (`FD`), followed by a 68-byte frame, followed by an 8-bit checksum byte. Looks like checksum byte might actually be a complement to get to FF.

* Read mem:
    * Tester sends `03` `addr_hi` `addr_lo` `bytecount_hi` `bytecount lo`
    * ECU responds with an echo of each byte as they are sent, followed by all the bytes requested from memory. The SW appears to expect a checksum complement byte to follow the payload, but only if the previously read location of FFDEh contained a value GTE 36h.

* Write mem:
    * Tester sends `08` `address_hi` `address_lo` `value`
    * ECU responds with negation of each byte in turn, followed by an extra 0xF0 at the end

* Notes:
    * It might make sense for the ECU to echo command bytes as their negation (requiring the PC to negate the received echo byte before comparing it to the previously sent byte), but it looks like the software is actually negating *all* bytes received from the ECU, even when they just represent ECU memory contents. This suggests that perhaps the ECU is always sending the negation of the intended value, either to obfuscate the interface or just as a result of the transceiver design.

* ECU memory locations
    * 0003: Speed sensor, bit 0 clear == low, bit 0 set == high
    * 0015: Synch sensor, bit 0 clear == low, bit 0 set == high
    * 108B: fault bits
    * 109E: Write AA to save trim value

* Data frame locations
    * 00: Throttle pot, 20mV per LSB
    * 02: A-Bank manifold depression, 8 mBar per LSB, 00 == 133 mBar
    * 04: A-Bank air temperature, <0C == short circuit, 0C == 152 deg C, FC == -44 deg C, >FC == open circuit
    * 05: B-Bank air temperature, <0C == short circuit, 0C == 152 deg C, FC == -44 deg C, >FC == open circuit
    * 0A: Battery voltage, 00 == 0.0V, FF = 24.0V
    * 13-14: 16-bit A-bank injector opening time, 1 uS per LSB
    * 1B-1C: Purge flow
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
    * 29: B-Bank manifold depression, 00 == 133 mBar, FF == 2093 mBar
    * 30-31: 16-bit B-bank injector opening time, 1 uS per LSB
    * 32: A-Bank boost valve mark/space
    * 33: B-Bank boost valve mark/space
    * 3C: Idle speed valve status, 00 == enabled, nonzero == disabled
    * 3F-41: Engine speed (TODO: determine format)
