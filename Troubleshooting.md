## Where do I start troubleshooting a problem with the board?

Hook the board up to your computer using a using a UART cable. This enables you to see what is happening in the Linux console using a Serial Port Monitor software like PuTTY, MobaXTerm, or Arduino IDE.

Using the UART connection you will also be able to login to your Linux installation. From there you can run terminal commands like in any regular Linux command-line interface.

With logs and data collected you can start a topic under [Discussions](https://github.com/johang/sd-card-images/discussions) to engage in discussion with others how to resolve your problem.

Note: The correct baud speed and COM settings is required or you will just see gibberish. Be aware of cheap PL2303x UART cables. They might not support your board's baud speed, or produce the right results. A higher quality UART chip FT232/FT232R/FT232RL/FT232BL might save you the trouble.