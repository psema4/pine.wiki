To emulate the Raspberry Pi on OS X, you need a version of QEMU that supports the ARM 1176 instruction set (QEMU version 1.1.0 _exactly_).

  * Upgrade Xcode to 4.3 or above.
  * Install the Xcode Command Line Tools (you can do this from within Xcode's "Downloads" preference pane).
  * Upgrade Homebrew to the latest version.  Older versions of Homebrew have an old version of QEMU that does not support the RPi's 1176 instruction set.  The necessary version of QEMU was added in [1a3c5ac](https://github.com/mxcl/homebrew/commit/1a3c5acdca4e93ddd164cdf569ad1026b95b3562).
  *  __IMPORTANT__:  At the time of this writing, the latest version of QEMU in Homebrew hangs indefinitely at startup.  You need version 1.1.0, NOT version 1.1.0-1.  Simply make sure you have the latest Homebrew, and do this:

````
$: cd /usr/local/ # Or wherever you installed Homebrew.
$: git checkout fadd912 Library/Formula/qemu.rb
````
  * Install QEMU: `$: brew install qemu -use-gcc` (Takes about 10 minutes on a MacBook Air)


##References:

  * <http://igor.gold.ac.uk/~mas01mjy/wp/?p=95>
  * <http://www.rpiforum.net/forum/tutorials/article/16-a-raspberry-pi-emulated-environment-on-osx-lion/>