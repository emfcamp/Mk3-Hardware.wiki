The Devboard Mockup is a lash-up of some development boards that we'll be using until we have initial prototypes.  It consists of:

* STM32F411E-DISCOVERY STM32 Board
* TI CC3100 BOOSTERPACK WiFi Board

# Installing micropython on the STM32F411E Discovery Board
## Install dependencies
    $ sudo apt-get install build-essential libreadline-dev libffi-dev git gdb-arm-none-eabi libnewlib-arm-none-eabi dfu-util

## Grab micropython
    $ git clone git@github.com:micropython/micropython.git

## Compile
    $ cd micropython/stmhal
    $ make BOARD=STM32F411DISC

# Flashing using GDB
## Grab and install stlink 
following the instructions at https://github.com/texane/stlink/blob/master/README
## run st-util in its own terminal
    $ sudo ./st-util 
    2015-08-28T21:58:14 INFO src/stlink-common.c: Loading device parameters....
    2015-08-28T21:58:14 INFO src/stlink-common.c: Device connected is: F4 device (low power) - stm32f411re, id 0x10006431
    2015-08-28T21:58:14 INFO src/stlink-common.c: SRAM size: 0x20000 bytes (128 KiB), Flash: 0 bytes (0 KiB) in pages of 16384 bytes
    2015-08-28T21:58:14 INFO gdbserver/gdb-server.c: Chip ID is 00000431, Core ID is  2ba01477.
    2015-08-28T21:58:14 INFO gdbserver/gdb-server.c: Target voltage is 2901 mV.
    2015-08-28T21:58:14 INFO gdbserver/gdb-server.c: Listening at *:4242...

## Start GDB
    $ arm-none-eabi-gdb build-STM32F411DISC/firmware.elf 
    GNU gdb (7.7.1+dfsg-1+6) 7.7.1
    Copyright (C) 2014 Free Software Foundation, Inc.
    License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
    This is free software: you are free to change and redistribute it.
    There is NO WARRANTY, to the extent permitted by law.  Type "show copying"
    and "show warranty" for details.
    This GDB was configured as "--host=x86_64-linux-gnu --target=arm-none-eabi".
    Type "show configuration" for configuration details.
    For bug reporting instructions, please see:
    <http://www.gnu.org/software/gdb/bugs/>.
    Find the GDB manual and other documentation resources online at:
    <http://www.gnu.org/software/gdb/documentation/>.
    For help, type "help".
    Type "apropos word" to search for commands related to "word"...
    Reading symbols from build-STM32F411DISC/firmware.elf...(no debugging symbols found)...done.
    (gdb) 

    (gdb) target extended localhost:4242
    Remote debugging using localhost:4242
    0x080478a0 in Reset_Handler ()

    (gdb) load

At this point, flashing the STM32 worked the first time i did it, but since then i've not been able to get it working.

# Flashing using DFU
This needs a bit of tweaking on your board:

Flip your STM32 Discovery over and find the solder bridge labelled SB20.  You'll need to bridge this with solder to enable the DFU bootloader.

Put a Regular Jumper between pin BOOT0 and VDD on the top of your Discovery board.  this forces the stm32 to run its bootloader instead of booting up the code as specified.

Use dfu-util to flash the new firmware:

    $ sudo dfu-util --alt 0 -D build-STM32F411DISC/firmware.dfu 
    dfu-util 0.8

    Copyright 2005-2009 Weston Schmidt, Harald Welte and OpenMoko Inc.
    Copyright 2010-2014 Tormod Volden and Stefan Schmidt
    This program is Free Software and has ABSOLUTELY NO WARRANTY
    Please report bugs to dfu-util@lists.gnumonks.org 

    Match vendor ID from file: 0483
    Match product ID from file: df11
    Opening DFU capable USB device...
    ID 0483:df11
    Run-time device DFU version 011a
    Claiming USB DFU Interface...
    Setting Alternate Setting #0 ...
    Determining device status: state = dfuERROR, status = 10
    dfuERROR, clearing status
    Determining device status: state = dfuIDLE, status = 0
    dfuIDLE, continuing
    DFU mode device DFU version 011a
    Device returned transfer size 2048
    DfuSe interface name: "Internal Flash  "
    file contains 1 DFU images
    parsing DFU image 1
    image for alternate setting 0, (2 elements, total size = 259052)
    parsing element 1, address = 0x08000000, size = 392
    Download	[=========================] 100%          392 bytes
    Download done.
    parsing element 2, address = 0x08020000, size = 258644
    Download	[=========================] 100%       258644 bytes
    Download done.
    done parsing DfuSe file

Remove the BOOT0 jumper and hit the reset button. You should get a USB drive and a serial port showing up.  Woo micro python!

## OSX setup
This will only allow compiling of the stmhal port, more work is needed to compile the unix port

From https://launchpad.net/gcc-arm-embedded grab and extract gcc-arm-none-eabi-4_9-2015q2-20150609-mac.tar I keep it in ```~/Developer/arm-cs-tools```, which is also added to my ```$PATH``` as ```~/Developer/arm-cs-tools/bin```

For dfu upload:

    $ sudo port install dfu-util

I've also got Xcode command line tools installed and have done the usually xcode-select install

    $ xcode-select --install

