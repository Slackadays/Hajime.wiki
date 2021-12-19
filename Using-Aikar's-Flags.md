# What are they?

Aikar's Flags is a set of flags for use with Java to help optimize the garbage collection system of Java so that MC servers experience fewer lag spikes with less impact. [Find the original blog post here.](https://aikar.co/2018/07/02/tuning-the-jvm-g1gc-garbage-collector-flags-for-minecraft/)

## Using them with Hajime

Hajime supports setting up a server file with Aikar's Flags in one step. 

- Download Hajime [here.](https://github.com/Slackadays/Hajime/blob/master/README.md)

- During the installation wizard, you may be asked a question regarding advanced server file options or Aikar's Flags directly. When prompted, enter "y" or "yes" to confirm the choice.

## Hajime's development state

The system that Hajime uses right now in its current state of development means that by default, there is an extra step to use Hajime and Aikar's Flags successfully together. 

- Once the server file is installed, copy the flags from `flags=` into `command=`. Then, pair those flags in the command section with the usual Java arguments.