# Project Pine

## An open source HTML 5 game console

Pine's goal is to provide a game console platform for HTML 5 games.  

__[Project status](https://github.com/jeremyckahn/pine/wiki/Status)__.

[Learn more about the project expectations](https://github.com/jeremyckahn/pine/wiki/Project-Expectations).

Discourse is welcome and encouraged.  __Please direct any discussion to the [Google Group](https://groups.google.com/forum/#!forum/pine-discuss)__.  Since this project requires a lot of research and experimentation before we can really start coding anything, it will be some time before there are many commits for this project.  Research and status updates will be posted to the Google Group and this wiki.  You are welcome to contribute!

## Technical stack

  * [Raspberry Pi](http://www.raspberrypi.org/)
  * Linux
  * [Google Chromium](http://www.chromium.org/)
  * [NodeJS](http://nodejs.org/)
  
## Plan

  1. Research technical feasibility
  2. Set up development environment
  3. Build Pine app for interfacing with games
  4. Run software on Raspberry Pi Hardware

## 1. Technical Feasibility

  Raspberry Pi runs on ARM architecture, so the stack needs to be compatible with it.

  * __Linux__: Going to first try the [Debian "squeeze"](http://www.raspberrypi.org/downloads) distro recommended on the Raspberry Pi site.  Also going to look at [Raspbian](http://www.raspbian.org/).
  * __Node__: [Confirmed to run](http://elinux.org/RPi_Programming) on the Raspberry Pi.
  * __Chromium__: Looks like it [should run](http://myraspberrypiexperience.blogspot.co.uk/p/chromium-browser.html).

_Outstanding question_:  How will this stack perform on an actual Raspberry Pi?  Can anyone with actual hardware test this?  The Chromium performance is the biggest concern.

## 2. [Development Environment](https://github.com/jeremyckahn/pine/wiki/Development-Environment)

For sanity, Pine's development workflow will be [optimized for virtual machines](http://dracosoftware.blogspot.com/2012/01/developing-in-virtual-machine.html).  Development should be possible on x86 machines running [OS X](https://github.com/jeremyckahn/pine/wiki/Installing-QEMU-on-OS-X), Windows or Linux.

## 3.  Build Pine app for interfacing with games

Still working out [Linux distro questions](https://groups.google.com/forum/#!topic/pine-discuss/bv8bfL4L4E0).

## 4. Running on Hardware

We don't yet have hardware to test on.