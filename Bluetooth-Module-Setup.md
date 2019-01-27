# HC-06

Connect HC-06 module to PC via USB-UART converter (e.g.FT232RL)
Use Arduino IDE built-in Serial Monitor.
Perform selections/actions in order shown in the picture:

![Arduino Serial Monitor for BT Setup](https://github.com/voroshkov/Chorus-RF-Laptimer/blob/master/docs/img/HC06SetupArduinoSerial.png)

If you don't see the `OK` response after sending `AT`, then:

1. try setting different baud rates one by one (sometimes modules come pre-configured to a baud rate other than 9600 (from 1200 to 115200)).
2. try changing "No line ending" to "Both NL & CR" and walk through available baud rates (as described in #1 above)

Typical session:

1. AT -> OK
2. AT+NAMECHORUS -> OKname
3. AT+PIN1234 -> OKpin
4. AT+BAUD8 -> OK115200

Available commands:

* **AT** : check the connection
* **AT+NAME**: Change name. No space between name and command.
* **AT+BAUD**: change baud rate, x is baud rate code, no space between command and code.
* **AT+PIN**: change pin, xxxx is the pin, again, no space.
* **AT+VERSION**