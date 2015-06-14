## File Permissions ##

timecircuits needs permissions to read/write from gpio and spi. The easiest way is to assure that the gpio and spi groups exists on the system and the user is part of the group.

To instruct udev to give the correct permissions to the groups, create the following files in `/etc/udev/rules.d`:

90-spi.rules:

`SUBSYSTEM=="spidev", GROUP="spi"`

91-gpio.rules:

`KERNEL=="gpio*", MODE:="0660", GROUP:="gpio"`