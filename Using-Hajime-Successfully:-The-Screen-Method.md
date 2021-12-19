Hajime currently supports several methods to start a server. One method, the "screen" method, uses the `screen` utility to start a server and give it its own terminal. 

This guide was written for Hajime version 0.1.8.

To use the screen method:

- Download and install Hajime.

- Open the configuration file of your server. If you [used Aikar's Flags](Using-Aikar's-Flags), then copy the content from `flags=` to `command=`.

- Assemble the complete screen command. It should look like this: `screen -S SomeName java -jar [flags] yourserver.jar`. Replace `SomeName` with a name you'd like to refer to when accessing screen. Paste Aikar's Flags, if you are using them, into the area between `-jar` and `yourserver.jar`. Replace `yourserver.jar` with your preferred Minecraft server .jar file.

- Make sure `method=` says `old` or the equivalent to make sure Hajime uses the command provided and not any other method.

- To access your server terminal while running, use `screen -r SomeName`.