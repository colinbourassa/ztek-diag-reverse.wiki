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
    * 108B: fault bits
    * 109E: Write AA to save trim value
