This page is the home of Pine development environment documentation.

# Virtualization / Emulation

Accurately emulating the entire stack well make everyone's life easier.  It is important to be able to do all development on an x86 laptop.

## Virtualization

This is a possibly flawed way to do development, because it doesn't fully emulate the Raspberry Pi hardware.  However, it _should_ be sufficient for most development tasks.  This is being researched.

  * [This RPi development VM](http://russelldavis.org/2012/01/20/new-raspberry-pi-development-vm-v0-2/) has been tested to work out of the box with [VirtualBox](https://www.virtualbox.org/).  However, it's unclear what productivity advantages this VM provides - the bundled toolset does not seem RPi-specific.

## Emulation

This would be the better option, if it's feasible.  Currently, [QEMU on OS X](http://igor.gold.ac.uk/~mas01mjy/wp/?p=95) is being investigated as a development platform.

If someone can research emulating an RPi-appropriate Linux distro on Windows and x86 Linux, that would be great.