Hajime is supposed to be super easy to install and use. Here's the current prerequisites as of version 0.1.9:

- A Linux, Windows, macOS, FreeBSD, or OpenBSD system. Certain features are missing on Windows, so Linux is the preferred option here.

- A Minecraft Java Edition server jar file. Hajime will work with non-Java software as well, but this requires a little reconfiguration.

- Java (Hajime doesn't need this directly, but you will need it for the server software to work :)

- (Optional) A terminal multiplexer like `screen` or `tmux` to help bootstrap Hajime.

The next steps are installation and setup. Here are the basic steps:

- If you're not using Windows, in a terminal, navigate to the directory where you want your server to be or where it already is. 

- Follow the instructions on the GitHub homepage or on https://hajime.sh to install for your platform.

- Follow the instructions from Hajime. For verison 0.1.9, say "manual" if it asks a question with an option of that.

- If you are not using a vanilla server, change "file" in the created server configuration file to your server jar of choice.

- If you run Hajime manually, I recommend that you make a `screen` terminal just for it (no need to worry about other screens) by using `screen -S haj ./hajime`.