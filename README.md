The Mega-65 MegaPET
====================

This is the MegaPET, the Commodore PET implementation on the MEGA-65 hardware.

There have been many different versions of PET, and the MegaPET supports all those I am aware of. It comes preset as a 8032; no additional files are required for this model. Just flash the core into a core slot as usual. There are versions for R3 and R6 boards.

Included features
-----------------

- The HELP key gets you to the options menu.
- There is an "About & Help" item to remind you of the keyboard layout and joystick config procedure.
- Copy the files from the "PET" directory in the release archive to the /PET directory on your sdcard.
- You can choose all known PET models by setting options in the menu and loading the corresponding ROM set from the /PET directory.
- Supported PET models and features are:
  - 8, 16 or 32 KB of RAM available to Basic programs.
  - PET 2001 with white-ish screen, screen snow, 4 screen memory mirrors, EOI which blanks the screen.
  - PET 3032 with green screen.
  - Normal (graphics) or Business (N or B) keyboards.
  - PET 4032 with or without CRTC.
  - ColourPET (as designed by Steve Gray).
  - PET 8032.
  - PET 8096 with the 64 KB RAM expansion.
  - PET 8296 with 128 KB of RAM and additional HiRes Emulator (HRE). If you consider the 8250 disk drive as built-in, you have a 8296-GD model!
  - SuperPET 9000 also known as MicroMainFrame with additional Super-OS/9 MMU (as designed by TPUG).
  - Dual floppy disk drive, switchable between models 4040, 8050 and 8250.
  - HDMI video output.
- Not supported:
  - the C2N datasette.
  - VGA video output.
  - the ACIA in the SuperPET (there isn't any output on the MEGA65 to connect it to anyway).
- If some program doesn't work, the most common reason is that the MegaPET is not set to the correct model for which the program was made.

See further down for details about all possible settings (there are many).

Source code
-----------

This project is organized in 2 git repositories. The main one contains a snapshot of the MiSTer2MEGA65 framework (which also brings the QNICE repo with it as as submodule). Much of the actual PET is in subdirectory `CORE/PET2001_MiSTer` which started as a clone of the PET2001\_MiSTer project. If you want to get the source code and build it, use these commands:

* `git clone https://github.com/Rhialto/MegaPET`
* `cd MegaPET`
* `git submodule init`      # to get the QNICE submodule
* `git submodule update`
* `cd M2M/QNICE/tools; ./make-toolchain.sh`   
* start Vivado, then open project `CORE/CORE-R6.xpr`, then "Generate Bitstream".

Releases
--------
Releases are publised on the MEGA-65 filehost and on github.

PET Models
----------

First, a bit about the different models of PET. MegaPET has several settings so that it can do all of them, but that also means that some combinations of settings make no sense and will not work. Additionally, you need to choose the correct set of ROMs for the hardware.

The MegaPET comes preset as a PET 8032.

Note that when I say ROM I do mean actual data that originally was in ROM chips. This in contrast to how people in emulator circles often seem to mis-use the word for other things.

At least the following variations of PET exist:

-   Basic 1.0
    These all have a "chicklet" keyboard, functionally identical to the N keyboard, no CRT controller chip, 60 Hz refresh, 40 columns, shifted characters can be lower case.
    These are the "2001" machines. `2001.rom` is the appropriate ROM for this, although you probably want to use `2001+ieee.rom` instead. It adds a ROM patch, taken from [VICE](https://vice-emu.sourceforge.io/), to make loading from disk drives work. For the correct character set, you need `PET2001-chars.rom`.

-   Basic 2.0
    The character generator ROM has changed: in upper/lowercase mode, the unshifted letters are now lower case.
    *   with N keyboard (Normal, or Graphic) (use `3032.rom`)
    *   with B keyboard (Business, without graphic symbols)	(use `3032b.rom`)

-   Basic 4.0
    *   with N keyboard (Normal, or Graphic) (`4032n.rom`) or
    *   with B keyboard (Business, without graphic symbols), (`4032b.rom`)

    and

    *   as upgrade for machines without CRT controller (`*-nocrtc.rom` files), or
    *   for new machines with CRT controller (default),

    and

    *   40 columns (`4032*.rom`), or
    *   80 columns (`8032b.rom`),

    and

    *   50 Hz screen refresh (and IRQ), or
    *   60 Hz screen refresh (and IRQ).

Fortunately not all combinations exist, but there are still a lot.

-   if there is no CRTC, this implies a screen refresh of 60 Hz and 40 columns.
-   80 columns implies a CRTC must be present, and a B keyboard; although N versions have been made by 3rd parties.

All the differences in display and keyboard manifest in the "editor" ROM. The Basic and Kernal ROMs only come in versions 1, 2 and 4 (apart from 2 cases of bug fixes which I will further ignore).

Later models are all variants of the 8032 model. These include a 64 KB memory expansion (making a 8096) and the 8296 which has 128 KB of memory (essentially the 64 KB memory expansion built-in and using 2 banks of 64 Kbit RAM chips).

A different and incompatible expansion is the SuperPET a.k.a. MicroMainFrame 9000: an 8032 with an additional 6809 CPU and ROMs, and a *different* 64 KB memory expansion.

This document cannot be a complete technical overview of everything PET-related, but this crash-course in the various models hopefully helps you to make sense of the available information on the Internet.

Programming Info
----------------

Two very good resources for programming PETs are "Programming the PET/CBM" by Raeto West (lots of text), and "The Complete Commodore Inner Space Anthology" by Karl J. H. Hildon (lots of lists and tables).

Menu
----

When you press the HELP key, the main menu opens.

### Model options...

goes to the submenu for model options (see below).

### Disk Drive, Unit 8

#### disabled, 4040, 8050, or 8250

This chooses if you want the disk drive and if so which type.
If you switch from one drive type to the other, the drive is reset so that its tiny little minds can adjust to the changed hardware around them.

- You can use disk images of type `.D64` (174 848 bytes) with the 4040.
- You can use disk images of types `.D80` (1-sided, 533 248 bytes) in the 8050. Reading double-sided `.D82` images might also work sometimes, but you have the risk of corruption and losing data on the second side (just the same as if you put a real double sided floppy in a real single sided drive).
- You can use disk images of types `.D80` and `.D82` (2-sided, 1 066 496 bytes) with the 8250.
When using a `.D80` disk image (single sided, for 8050 drives), the first disk access will result in an error.  This is normal behaviour of the 8250 drive.

#### 0:\<Mount Drive>, 1:\<Mount Drive>

The dual drive units have 2 drives and here you can insert a disk image into either one.  Use the correct disk image for the disk unit type.

### HDMI: 720p 50 Hz 16:9

This is actually a submenu where you can choose from several display resolutions. The HDMI-compatible display is created via a frame buffer, so there is no direct link between the PET's output frame frequency and the display. Note that in many cases VGA monitors cannot handle the quirky PET video output, and this can give a disappointing result. Use HDMI for best results.

### HDMI: CRT emulation

This option is enabled by default and creates the "scanline effect". When disabled, a different filtering is used which (at least on my screen) seems to hide some pixels, so it is less recommended.

### HDMI: Zoom-in

This crops a lot of the screen border and uses the full HDMI wide-screen width. This affects the aspect ratio of the characters. It works out the best for the 8032 lower-case screen. For other cases, choosing a 4:3 or 5:4 screen output may work better.

### Joystick(s)

You can choose from 3 joystick emulation modes (one at a time).

#### Keyboard

The first (front) joystick controls the digit keys on the numeric part of the keyboard (`12346789`), which is how most games are controlled.
The fire button maps to the A key by default.
See below for how you can change the mapping.

#### 1 (Space Invaders+)

Support 1 joystick on the user port. The user port bits are 0=left, 1=right, 2=up, 3=down, 5=fire. This is "Space Invaders compatible".
Setting this option turns off "Userport controls RAM".

#### 2 (Stupid PET Tricks)

Support 2 joysticks on the user port, compatible with the Stupid PET Tricks joystick adapter. The user port bits are 0=joystick 1 up, 1=down, 2=left, 3=right, 4=joystick 2 up, 5=down, 6=left, 7=right. The fire buttons are signalled as up and down simultaneously (which normally can't happen).
Setting this option turns off "Userport controls RAM".

#### Flip Joysticks

With this option you can flip (or swap) both joysticks, for the case that they are plugged in the wrong port.

### About & Help

Here are 2 help screens to remind you of the keyboard mapping, and very briefly how to configure how the joystick maps to the keyboard (if you selected that mode for the joystick).
You move between the pages with cursor-left and cursor-right, and exit with the space bar or the STOP key.

Model Options
-------------

These are the settings in the "Model options..." submenu.

### 2001 screen blank etc

This option enables the "2001 quirks":

  - screen snow, when the CPU accesses screen memory at the same time as the video system.
  - the screen blanks when EOI is sent on the IEEE-488 bus. This is used by the ROM to mask the previous effect when scrolling (only the non-CRTC ROMs do this).
  - the 1 KB of screen memory $8000-$83FF is repeated 3 more times, up to $8FFF. Later models go only up to $87FF.

For the full "2001 experience", enable this option, "2001 white" and "8 KB". Disable "B Keyboard", "80 columns" and "CRT Controller". Further, load "2001+ieee.rom" (which allows you to use the disk drive, so this is cheating a bit).

### 2001 white

This changes the display colour to an approximation of that of the 2001, which was a slightly blue-ish white.
The default colour is green.

### B keyboard

Normally an N (normal) keyboard is used, but with this option the Business mapping is used. This setting needs to correspond to what the Editor ROM expects. See below for the mapping from the Mega-65 keyboard to the PET keyboard types.

### 6545 CRT Controller

This option enables the CRT Controller, as present in the 40xx and 8xxx models. When enabled you need an Editor ROM that supports it. (You can mostly get away with using an Editor ROM that expects a CRTC when you have it disabled). Disabling this option also disables the 80 columns option.

### 80 columns

This enables 80 columns of text (rather than the default 40), making an 8xxx model. Again, needs an Editor ROM that supports it. Most of those also expect a B keyboard and all need a CRTC. Therefore enabling this option sets the CRTC option too.

### ColourPET rgbi

This enables the [ColourPET extension](http://cbmsteve.ca/colourpet/index.html) from Steve Gray. It is made for 40 columns but in principle it could be made to work with 80 columns. Again, needs a supporting [Editor ROM](http://cbmsteve.ca/editrom/index.html) such as `4032n+colour.rom`. Enabling this option sets the CRTC option too.

Without a supporting Editor ROM, the colour memory ($8800...) will be initialized to all zero bytes and your text will be black on black: invisible. (On real PET hardware, screen memory is random on power-on). To help a bit with that, the "2001 white" option will partially override the Colour option and display in b/w, while keeping the colour RAM enabled so you can initialize it.

### 8 KB memory, 16 KB memory, 32 KB memory

A group of 3 options. Choose one for the amount of "normal" memory (available to Basic).

### 8096 memory expansion

Adding to a 8032, this enables the optional expansion board with 64 KB of RAM, controlled by a write-only Control Register at $FFF0. This brings the amount of RAM to 96 KB, hence the model name 8096. For programming details, see the [8296 Supplement](https://www.zimmers.net/anonftp/pub/cbm/pet/manuals/8296supplement/8296supplement.html) sections 2.1 and 2.2.

### 8296 memory expansion

This enables the memory configuration of the 8296. This model simplified the memory hardware by using 128 KB of RAM in 2 banks of 64 KB, instead of separate Basic, screen and expansion RAM. This maps an additional 32 KB of RAM at $8000-$FFFF "behind" the ROMs and I/O space. For details, see the [8296 Supplement](https://www.zimmers.net/anonftp/pub/cbm/pet/manuals/8296supplement/8296supplement.html) sections 2.3 though 3.

If you select this option then normally you would also select the 8096 memory and its Control Register. In theory you could have an 8296 and remove the 8096 style extra 64 KB RAM chips (and the Control Register), so it's a separate option. But in practice I estimate that nobody would do such a silly thing.

Selecting this option also includes the HRE (HiRes Emulator) with its memory control register at `$E888`.
This option also disables "screen snow" because the current implementation would have way too much "snow", and the combination didn't exist in real hardware anyway. Setting this option also enables 8096 and disables SuperPET.

#### $9000 RAM, $A000 RAM

Activates (pulls down) the `/RAM SEL 9` respectively `/RAM SEL A` signals (see the Supplement section 2.4: JU1, JU2).
This makes it for example possible to LOAD ROM images into the EPROM socket address spaces $9xxx and $Axxx, if you have them as PRG files (with start address) on a floppy disk image. These suboptions are only effective when 8296 is enabled.

#### Userport controls RAM

Let the user port bits 0, 1, and 2 control `/RAM SEL A`, `/RAM SEL 9` and `/RAM ON` (see the Supplement section 2.4: JU3, JU4, JU5). This overrides the other 2 options.

Since the memory mapping sometimes depends on bit 6 (I/O Peek Through) of the $FFF0 Control Register, it is recommended to enable the 8096 memory expansion as well when you use this option.

This offers yet another way to replace the ROMs by RAM and run with dynamically modified ROMs. Just copy addresses $B000-$FFFF (skipping $FFF0 and $E800-$E8FF) to themselves, which copies the ROMs into RAM. Set $FFF0 to $40 (I/O peek though). Then enable this option, write some values to the user port, and finally set the 3 user port bits to output.

The HRE (HiRes Emulator) has a write-only memory mapping register at `$E888` which also controls these 3 signals. Bit 0 controls /ramSEL9, bit 1 /ramSELA, bit 2 /ramON, and bit 7 must be set to enable this. In the MegaPET, the Userport control preference overrides the `$E888` register. I don't know if this matches original hardware; if I have evidence that it does not then I will change it.

Setting this option disables joystick emulation on the user port, and changes it to emulation via the keyboard. This suboption is only effective when 8296 is enabled.

### SuperPET

This enables the SuperPET expansion board. This is another expansion based on the 8032. It is not compatible with 8096 or 8296 expansions. Setting this option unsets the 8096 and 8296 options.

The SuperPET has its own type of memory expansion: RAM is mapped in blocks of 4 KB at a time at $9xxx. Which bank is mapped is selected by a bank switch register at $EFFC. Bits 0-3 select the bank number.

#### Use 6502 / 6809 cpu

The SuperPET has an extra cpu of type 6809 from Motorola. Only one can run at a time. Here you can choose which one, but these suboptions only have effect when the SuperPET is enabled. Otherwise the 6502 is active.
(There is also "program control" in the original hardware but this is not implemented.)
When you switch to the other CPU you may need to press the reset button (on the left side of the MEGA65).
The ROM contents for this are pre-loaded into the core.

The Super-OS/9 MMU from TPUG is built-in and always enabled if the 6809 is active. It is meant for running OS-9 as adapted by TPUG.

There is [software and documentation](https://www.zimmers.net/anonftp/pub/cbm/pet/SuperPET/os9/index.html) at the Zimmers site. The [TPUG cd](https://archive.org/details/tpugusersgroupcd) contains lots of SuperPET software. 

### PET ROM: \<Load>

Load a ROM file that corresponds to the hardware options you have chosen. The file browser starts looking in the sdcard's /PET directory. You need to reset the MegaPET after loading a different ROM (press the reset button on the left side of the case).

See below in the Rommaker section for how these are put together.
Unfortunately the MiSTer2MEGA65-framework does not save the name of the loaded ROM to the petcfg file.

### Charset: \<Load>

Load a character generator ROM appropriate to the selected PET model. These can be 2 KB or 4 KB. Only the non-reversed characters are present. Inverting them is done in hardware.

The optional second half of the 4 KB character ROM can be used by setting MA13 (`poke 59520,12: poke 59521,3*16`). The MegaPET comes loaded with the character ROM from the SuperPET, which has ASCII and APL characters in the extra part.
Similarly the screen as a whole can be inverted by unsetting MA12 (use `poke 59521,0*16` or `2*16`).
These features only work with the CRTC, and these address bits may be repurposed in later PET models: the HRE uses MA12.

Unfortunately the MiSTer2MEGA65-framework does not save the name of the loaded ROM to the petcfg file.

### Drive ROM: \<Load>

Actually I didn't test this yet. There aren't so many alternative ROM sets for 4040 or 8250 drives, but they do exist.

The layout of these ROMs is as follows:
* `0000`-`3FFF` DOS ROM *(16 KiB)*
* `4000`-`47FF` Controller ROM *(2 KiB)*
The DOS ROM can be up to 16 KiB, however the standard 4040 DOS ROM is only 12 KiB.
In that case, the first 4 KiB of the ROM should be padded with `FF` bytes to align the ROM properly.
When the Controller ROM is only 1 KiB, the first 1 KiB should be padded with `FF` bytes to align the ROM properly.

Unfortunately the MiSTer2MEGA65-framework does not save the name of the loaded ROM to the petcfg file.

Keyboard Mapping
----------------
MegaPET can be set to both keyboard layouts. Use the submenu item `B keyboard` to choose the B layout. The N version is default.

Both layouts have a numerical keypad, which the Mega-65's keyboard is unfortunately lacking. Therefore some compromises have to be made. Apart from that, the keyboard has more or less all required keys.

### N keyboard

* `CTRL`: works as the `OFF/RVS` key
* `0123456789/*+=.-` keys are keypad keys
* `!"#$%&'()<>?[]` are shifted on the Mega-65 keyboard but the shift key will be ignored for the PET.
* `Mega` + the above keys: if you want to access the PET graphic characters on `!"#` etc, additionally press the `Mega` key. This *will* activate the PET's shift key.

The ROMs slow down scrolling if you press the OFF/RVS key.

### B keyboard

The B keyboard has 2 sets of number keys (and `.`): once on the numeric keypad, and once on the main. By default typing these keys will activate the version on the PET's main keyboard.

* `Mega` + `1234567890.`: use the keypad version of the key.
* `Mega` + `[]`: press the PET's shift key along with the main key. Normally this makes no difference, but potentially some software cares.
* `ALT` functions as `REPEAT`
* `ESC` and `TAB` are 2 more extra keys compared to the N keyboard
* `CTRL`: works as the `OFF/RVS` key

The ROMs slow down scrolling if you press the `<-` key (arrow left, not the cursor key). `:` works as a no-scroll key.

Because the B keyboard was designed for "Business" use, the keyboard shows none of the graphics characters. In fact you cannot type any graphics characters, other than the ones that are on the letter keys.

### Diagnostic Sense

Normally the PET's memory counting is destructive. This is annoying when you're trying to debug some program: pressing reset causes you to lose the memory contents. However in ROM versons 2 and higher there is a built-in monitor available. This monitor is entered if the so-called "diagnostic sense" line is pulled low when resetting.

On the MegaPET you can press `Mega` + `CTRL` to pull down the diagnostic sense line. While holding these, additionally press the reset button. Since both are on the left-hand side of the Mega-65, you can conveniently press `Mega` + `CTRL` with a thumb while using a finger around the corner for the reset. This will land you in the machine language monitor.

There's more: you're not yet out of the woods. Type a semicolon followed by RETURN; PET will respond with a question mark. Now move the cursor back to your register display line, and change the Stack Pointer (SP) value from 01 to F8. This strange procedure is important: you must follow it exactly. Once you've done so, you're clear. You may return to Basic with an X if you like, or proceed in the MLM.

Source: Jim Butterfield in [Compute! Magazine, issue #1, page 89](https://archive.org/details/compute_0001_fal79/page/88/mode/2up) I would recommend reading all early issues of Compute! for interesting information about your MegaPET.

The Diagnostic Sense signal gets its name from its function in ROM version 1. It causes the PET to execute diagnostic test code. However this requires a test harness which is not emulated, so effectively it will do nothing useful.

### NMI (Non-Maskable Interrupt)

On actual PETs, the NMI input is not implemented, and it is always pulled up (inactive). However ROM versions 2 and 4 do include a working NMI vector. It jumps fairly directly to the READY prompt, so it may sometimes get you out of trouble. In the SuperPET's 6809 mode it also sometimes works (I did not explore this fully). The Basic 1 ROMs do not have an valid NMI vector, and asserting NMI will cause the PET to hang.

In the MegaPET, the `MEGA`+`RESTORE` keys pressed together generate the NMI signal.

### The LEDs

The LEDs are RGB-type LEDs and can take any colour. The colours are used to indicate some states of the PET.
The drive LED has to take the daunting task to represent 3 distinct LEDs on the disk drive. These are mapped to the 3 basic colours:

- the red component is lit if the disk's error LED is on
- the green component is lit if drive 0 is active
- the blue component is lit if drive 1 is active

This means you can get mix colours if several of the disk's LEDs are on. The red is deliberately brighter than green and blue so it is better visible.

The Power LED can take 3 different colours:

- blue when the core is in reset state
- yellow when the disk cache is dirty and/or is being written to the sdcard
- green at other times when the Mega-65 is on.

Joystick-to-keyboard Mapping
----------------------------

Most games use the numberpad to control directions. Therefore, by default the joystick directions map to the number keys. However, which key is the "fire" key differs widely between games. By default it is set to the `A` key.
The mapping is done with the PET keymap, based on the scancode that the kernal works with, so it differs between the 2 keyboard layouts. Therefore the defaults are restored when you change between the layouts.

To configure which key is pressed when you click the "fire" button:

- Press and release the Mega + F keys (F for Fire).
- If you need no shift key for your PET key:
  - Press the key you want to be the "fire" key. The very first key counts.
  - Release the key.
- Otherwise, if you do need shift:
  - Press shift first.
  - Press the "main" key.
  - Release the keys in opposite order (shift last).

The "complicated" procedure with shift is because there are keys which need a shift key pressed on the Mega-65 keyboard, but which do not on the PET's keyboard (like `<`, `>`, `[` or `]`).

You can also configure the keys that are pressed by the 8 directions of the joystick. To make this less tedious than repeating a procedure like the one above 8 times, it is streamlined into setting all 8 keys in a single procedure. You cannot set an individual direction.

- Press and release the Mega + J keys (J for Joystick).
- Repeat 8 times for the 8 directions (in the order of the numeric keypad 1, 2, 3, 4, 6, 7, 8, 9 skipping 5):
  (this is the same as for the fire button, each time)
  - If you need no shift key for your PET key:
    - Press the key you want for the direction. The very first key counts.
    - Release the key.
  - Otherwise, if you do need shift:
    - Press shift first.
    - Press the "main" key.
    - Release the keys in opposite order (shift last).

Unfortunately there is no feedback about how far you progressed into this procedure. But since each change takes effect immediately, you can move the joystick and observe the keypress.

For the rare case where you want to map to a shift key: this can also fit into this pattern. Press the *other* shift first, then the shift key you want (which is now the second key). Then release them in opposite order.

The joystick mapping is not reset by a (short) PET reset, but it is by a (long) core reset, and by a keyboard layout change. This also resets the configuration sequence.

Rommaker
--------
MegaPET ROM files are 32 KB which cover addresses $8000-$FFFF. The first 4 KB, $8000-$8FFF aren't actually used (this is screen memory area) but this is simpler for the implementation. The range $E800-$E8FF also isn't used since this is where the I/O chips are addressed.

The Python program `./CORE/PET2001_MiSTer/roms/rommaker.py` is included to help with creating ROM sets from the parts that are separately available. This can be helpful to make new combinations that aren't supplied here.

It has built-in knowledge of many ROM part numbers to know at which address they belong. For unknown ones, it falls back to an address in the file name.

You use it by calling `python3 rommaker.py -o OUTPUT file1 file2` or `python3 rommaker -p PRESET` (use `-p help` to see which presets are available). `.rom` is automatically appended. Also a `.hex` file is created, suitable for using in core development.

You can also use the rommaker to modify an existing 32 KB ROM file, by listing it as the first input. The next ROM files will be overlaid on top of this, effectively modifying the contents. This would be convenient for plugging for example a Toolkit ROM into the $9xxx, $Axxx or $Bxxx EPROM socket. As long as the file name contains "9000", "a000" or "b000", rommaker knows where to place it.

PET ROM files are easily found online by googling for the part numbers known to rommaker.

Possible future work
--------------------
- The method that QNice uses to copy data to and from the disk drive's internal track buffer should be made faster. Currently it can take more than 20 ms which caused time-outs in the FDC. This has a workaround but it slows down the drive.
- When there is an expansion board which can support an external RS-232 port, the ACIA can be added to the SuperPET. If the M2M framework supports this too.
- Similar for an extra numerical keypad: the keyboard could be improved.
- Supply the disk unit with a track buffer for each drive, instead of a shared one.
- Implement keyboard "ghosting". Normally this is considered a hardware bug but in the B keyboard table there are a few entries for unused keys that may be reached by ghosting, and produce somewhat useful control codes.
- Turbo mode, with 2x, 4x CPU speed. Probably won't speed up VIA timers and the disk unit. May also be tricky for the 6809.

CREDITS
-------

This project is based on, and would have been impossible without, the following other projects:

* [MiSTer2MEGA65](https://github.com/sy2002/MiSTer2MEGA65) by MJoergen and sy2002 is a framework to simplify porting MiSTer cores to the MEGA65.
* [Pet2001_Nexys3](https://www.skibo.net/projects/pet2001fpga/) which in turn evolved into
* [Pet2001_Arty](https://github.com/skibo/Pet2001_Arty) [Project page](https://www.skibo.net/projects/pet2001_arty/), which was the starting point for
* [PET2001_MiSTer](https://github.com/MiSTer-devel/PET2001_MiSTer) from sorgelig. This was the starting point for the MegaPET core.
* [C64_MiSTerMEGA65](https://github.com/MJoergen/C64_MiSTerMEGA65) by MJoergen and sy2002 and contributors. I used the 1541 from this, and converted it to a 2031 drive (replaced the serial IEC bus with a parallel IEEE-488 bus) so it can connect to a PET.
* The work-in-progress [CBM-II_MiSTer](https://github.com/eriks5/CBM-II_MiSTer) from which I first used the 6845 CRTC and the 4040 / 8250 dual disk drive. Big thanks to Erik Scheffers for his improvements.
* The BBC micro implementation [BeebFpga](https://github.com/hoglet67/BeebFpga) from which I used the updates to the CRTC.
* Steve Gray's [ColourPET](http://cbmsteve.ca/colourpet/index.html) and [Edit ROM](http://cbmsteve.ca/editrom/index.html) projects. 
* The [VIA 6522](https://github.com/GideonZ/1541ultimate) from Gideon Zweijtzer, commit 9be4339e19996249f33efed0fcd340b3fac0b2b3 dated Sun Jul 20 12:55:22 2025 +0200 ([cbf5d288](https://github.com/GideonZ/1541ultimate/blob/cbf5d2884d65a37c051e2d0c9a7a0ae41b9e2fb5/fpga/1541/vhdl_source/via6522.vhd) dated Fri Jun 25 07:23:20 2021 +0200 for the VIA itself).
* The [6809 cpu core](https://github.com/cavnex/mc6809) from Greg Miller, commit [17e94a6e](https://github.com/cavnex/mc6809/tree/17e94a6ef163be8b79a9b15b2e814847b6062f0f) dated Thu Nov 26 13:54:48 2020 -0800.
* The ["synchronous" version of the 6809](https://github.com/RndMnkIII/mc6809is) from Sorgelig and RndMnkIII.
* The [MMU for Super-OS/9](https://mikenaberezny.com/hardware/superpet/super-os9-mmu/) from the [Toronto PET Users Group](https://www.tpug.ca/) (TPUG)

Release Notes
-------------

### v1.4

Just a few small changes that each separately would not be worth a release.

- [QNICE fix for FAT32 directory listings](https://github.com/sy2002/QNICE-FPGA/issues/204).
- Fixes for the 2001+ieee ROM; see [VICE bug 2280](https://sourceforge.net/p/vice-emu/bugs/2280/).
- Optimized the access of Hyperram a bit (read-ahead caching for lower latency).
- The -no8050 version seems no longer needed: at least v1.3 was reported to work fine on a R3 board.

### v1.3, v1.3-no8050

- Correct a calculation error in the use of HyperRAM for the disk images. This was found when using HyperRAM more efficiently (using both bytes of each word).

### v1.2, v1.2-no8050

- Unbreak the 6809 ("I didn't change anything!"). Use the 6809is core now which may or may not make a difference.
- Menu items now get automatically (de)selected to avoid incompatible combinations.

### v1.1, v1.1-no8050

- Added joystick support.
- Added a way to trigger an NMI (which didn't even exist on real PETs).

### v1.0.1, v1.0.1-no8050

- In this version it has been made easy to disable (at build time) the 8x50 disk drives, together with their use of HyperRAM. At least some R3 boards freeze with a barcode pattern when the disk drive is accessed (see https://github.com/Rhialto/MegaPET/issues/1)

### v1.0

- Just minor changes to the README.md, and the version number of course.

### v0.00016

- This is intended to be the last pre-release before version 1.0.
- Removed the "welcome screen" and moved it to a "About & Help" menu item.
- Fixed SWI3 instruction in the 6809 (it used the wrong vector) and now Super-OS/9 boots.
- Fixed some small memory mapping bugs for 8296 and OS9 flat mode.
- Reorganized the separate `PET_MEGA65` and `PET2001_MiSTer` repositories into a single `MegaPET`, preserving history.
- Improved "empty bus" reading. But the $9xxx and $Axxx ROMs are still present and (in most versions) filled with fake-empty values.
- Removed "audio improvements" menu item since I didn't hear any effect from it, and the audio is filtered alread inside the core.
- Removed the faint red "test signal" from the screen output.

### v0.00015

We now have a PET 8296-GD *and* a SuperPET! (not at the same time)

- Add HRE graphics (324890-01) to the 8296 (so it is enabled if 8296 is enabled). HRE stands for High-Res Emulator; the "emulator" part means that the drawing is done in software, so quite slow compared to the HSG (High Speed Graphics, 324402-01). The HRE ROMs are included in the 8032b set: `SYS 9*4096` to initialize the BASIC extension. They are pretty compatible with the [HSG](https://mikenaberezny.com/hardware/pet-cbm/cbm-hsg-graphics-board/) software; the [HSG demos](http://www.cbmsteve.ca/hsg/) also run. This makes the MegaPET an 8296-GD.
- Tweaked "HDMI: Zoom-in" a bit more so it (just) shows the whole HRE image.
- Set the ascal filter when CRT emulation is off to bicubic. This seems to be the least bad of the options, but it still seems to lose pixels here and there.
- Added 8050 as a floppy disk drive model option, for `.d80` floppy images. Do not put `.d82` images into this drive!
- First phase of adding a SuperPET: an extra board that plugs into the 6502 socket and just passes through the 6502.
- Second phase of SuperPET: adding the 64 KB memory expansion and the I/O registers which control it.
- Third phase: add the 6702 dongle chip.
- Fourth phase: add the 6809 cpu and its ROMs.
- Next: Fifth phase: add the SuperOS/9 MMU from Toronto PET Users Group (TPUG). Unfortunately, Super-OS/9 doesn't boot. This may be a bug in the MMU, or equally well in an earlier phase.
- The menu system doesn't show it, but you can't have SuperPET and 8x96 expansions at the same time. Internally in the core it is enforced that if you select both at the same time, you get neither. You could simply not plug in all those boards at the same time. Furthermore, the same 64 KB of RAM in the MegaPET is used for both.

### v0.00014

This prerelease is again mostly a floppy disk drive bugfix edition.

- Made the "HDMI: Zoom-in" option more useful. It now zooms in to the maximum area of those used by the usual ROMs. It may need some further small adjustments to improve aspect ratios, if possible.
- Switched to a more authentic editor ROM for the 8032. I noticed that the previous one only left one vertical pixel between text characters, instead of the 2 that it is supposed to do. You need to update the `/pet/8032b.rom` file on your sd-card to keep the rom file in sync with the builtin one.
- Make disk errors a bit more visible by using more red in the LED and less green. The activity LEDs for both drive now also (usually) don't light up at the same time, which reduces confusing colour combinations.
- More improvements/bug fixes in the floppy disk drive regarding track buffer management. One bug in the M2M framework contributed to this as well and was fixed (nr 52).

### v0.00013

This prerelease is mostly a bugfix edition. Finding (hopefully good!) fixes for two problems took some time.

- Fixed the reset bug with the symptom that, after a reset, there was a chance that the HELP key did not work any more. (This was because the QNICE CPU was waiting forever on a hyperram bus transaction).
- Worked around the disk drive issues with write errors. The 8250 is no longer Read Only (and the 4040 also works better again).
- You can switch the disk drive type directly (it always reset automatically).
- Loadable disk drive ROMs since upstream supports this now.

### v0.00012

This prerelease adds/changes, compared to v0.00011:

- Uses the MiSTer2MEGA65 framework version 2.0.1.
- Fixes the bug where the keyboard becomes unresponsive after leaving the menu.
- Adds [8296-style](https://www.zimmers.net/anonftp/pub/cbm/pet/manuals/8296supplement/index.html) memory extension (extra 32 KB of RAM "under" the ROMs) for a total of 128 KB.
- The presence of the disk drive is now optional.
- New 8250 floppy disk drive type. Unfortunately there is an upstream bug, and this type is effectively Read Only for now.
  - When switching types, go via "disabled" as an intermediate step (this resets the drive).
  - You can still use disk images of type `.D64` (174 848 bytes) for the 4040.
  - You can use disk images of types `.D80` (533 248 bytes) and `.D82` (1 066 496 bytes) for the 8250.
    When using a D80 disk image (single sided, for 8050 drives), the first disk access will result in an error.  This is normal behaviour of the 8250 drive.
  - Use the correct disk image for the disk unit type.
  - Disk images are stored in Attic RAM.
- Together this makes the MegaPET a 8296-D. Although that actual model had a different CRT and so required a different Editor ROM.

### v0.00011

This prerelease adds/changes, compared to v0.00010:

- Starts up as model 8032: with CRTC, 80 columns, B keyboard, 8032b.rom. Some people preferred this.
- Updated ColourPET editor ROM `4032n+colour.rom` to [cpet-c0-40-n-mega-wedge (2025-01-31).bin](https://github.com/sjgray/cbm-edit-rom/blob/269e4fb2f405f558f6d94e1a3dfefce39e28b60b/binaries/ColourPET/Test/cpet-c0-40-n-mega-wedge%20(2025-01-31).bin). Copy the new version to your sdcard.
- Imported 4040 dual disk drive from [CBM-II_MiSTer core](https://github.com/eriks5/CBM-II_MiSTer/tree/e011b6586fce3deaf1a7e5ce361e8cd2ff80420e/rtl/ieee_drive) by Erik Scheffers. This drive is not considered final yet so there may be updates in the future.
- Loading custom drive ROMs is for now not possible (the feature is missing from the 4040's code).
- There are 3 LEDs to show (2 drive activity LEDs and the error LED). I tried to map them to the 2 halves of the M65's drive LED but you could not really see a difference between left and right in most cases. So I mapped them to colours: red = error, green = drive 0, blue = drive 1.
- The Power LED is yellow when the drive cache is dirty and/or being flushed. This previously was the task of the drive LED.

### v0.00010

This prerelease adds, compared to v0.00009:

- Steve Gray's [ColourPET](http://cbmsteve.ca/colourpet/index.html) board. Try it with [GridRunner](https://milasoft64.itch.io/gridrunner). I have included a test version of an editor ROM set for 40 columns `4032n+colour.rom`, specially created by Steve Gray for the MegaPET. Keep an eye on [github](https://github.com/sjgray/cbm-edit-rom/tree/master/binaries/ColourPET) for updates.
- You can now select 8, 16 or 32 KB as the basic memory size.
- 64 KB memory extension board, [8096-style](https://mikenaberezny.com/hardware/pet-cbm/cbm-64k-ram-expansion/). Not so well-tested but it seems ok. This brings the total amount of RAM to 32 + 64 = 96 KB.
- The optional second half of the character ROM can now be used (if it is 4 KB), by setting MA13 (`poke 59520,12: poke 59521,3*16`). The MegaPET comes loaded with the character ROM from the SuperPET, which has ASCII and APL characters in the extra part. To go back to normal use `poke 59520,12: 59521,1*16`.
- Similarly the screen as a whole can be inverted by unsetting MA12 (use `poke 59521,0*16` or `2*16`).
  These features only work with the CRTC, and these address bits may be repurposed in later PET models: for example, the HRE uses MA12.
- Incorporated upstream fixes from the to-be-released next version of the M2M framework, fixing the "barcode" issue that affects a small number of Mega65 revision 6 machines.

### v0.00009

This prerelease adds, compared to v0.00007:

- 80 columns of text. Enabling this option automatically enables the CRTC too, but you need to load the `8032b.rom` yourself. You will also need to enable the following new feature:
- B-type ("business") keyboard. By itself this is not so interesting, since with the symbolic mapping of the Mega-65 keyboard you don't notice much difference (but do refer to the keyboard mapping section below).
- 2001-style screen snow. This is enabled as part of "2001 screen blank etc". This option affects 2001-specific quirks as part of the "etcetera". At his time they are:
  - screen snow, when the CPU accesses screen memory at the same time as the video system.
  - the screen blanks when EOI is sent on the IEEE-488 bus. This is used by the ROM to mask the previous effect when scrolling (only the non-CRTC ROMs do this).
  - the 1 KB of screen memory $8000-$83FF is repeated 3 more times, up to $8FFF. Later models go only up to $87FF.
- I have extended the set of ROMs with B keyboard and 80 column ROMs. You can get more variants from the well-known Zimmers site.
- I am including a `petcfg` file which you can copy to the `/PET` directory on the sd-card. It will remember the menu selections. Unfortunately not the ROM file you loaded, so it is less useful than it could be. Actually I would recommend against using this. It got me into a scare when I left it set to 80 columns, and on the next load of the core I just got a black screen, because the corresponding ROM was not loaded any more...

### v0.00007

As of v0.00007, the core features:

- R3 and R6 versions. I have an R6 myself and the R3 is generated from the MiSTeR2MEGA framework but not tested.
- PET with or without CRTC (the CRT Controller which is used in later models)
- 40 columns only
- with "2001" properties, or without (= screen blanks when EOI is sent, screen memory has more mirrors)
- with "2001" blue-ish white, or green screen
- for now, some ROM files are available from https://github.com/Rhialto/PET_MEGA65/releases/tag/v0.00005
- a 2031 floppy drive on the IEEE bus. At some point this will become a 4040. Even an 8250, if I can store disk images in Attic RAM (the 2 drives with 1 MB per disk image is too much for the BRAM in the core, I think).
- default directory for the SD-card file selector is "/PET" so storing your ROM files and disk images is probably the most convenient.
- the core includes the "4032n-nocrtc" ROM by default, so it is usable even before you copy over ROM files or whatever to your SD-card.
- Furture plans include saving the settings, 80 columns, ColourPET mode, 8096 memory expansion, 8296 memory expansion, but nobody knows when those things might be realised.

I have only tested IMDH output, not VGA output. One report mentions that VGA output isn't very good. As far as the VGA output follows the PET core output, rather than the scaled output, this is to be expected: PET video timings are certainly not "standard" and differ from ROM to ROM. Many have a 16 KHz line frequency but I think 20 KHz and other values occur as well.


/* vim:lbr
