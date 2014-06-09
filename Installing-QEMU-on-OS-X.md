To emulate the Raspberry Pi on OS X, you need a version of QEMU that supports the ARM 1176 instruction set (QEMU version 1.1.0 _exactly_).

  * Install and upgrade Xcode to 4.3 or above.
  * Install the Xcode Command Line Tools (you can do this from within Xcode's "Downloads" preference pane).
  * Install the latest version of [Homebrew](http://mxcl.github.com/homebrew/).  Older versions of Homebrew have an old version of QEMU that does not support the RPi's 1176 instruction set.
  *  __IMPORTANT__:  At the time of this writing, the latest version of QEMU in Homebrew hangs indefinitely at startup.  You need version 1.1.0, NOT version 1.1.0-1.  QEMU 1.1.0 was added in [2b7b4b3](https://github.com/mxcl/homebrew/commit/2b7b4b3027d43d3e868cd916de80c8ca125a492d#Library/Formula/qemu.rb).  Simply make sure you have the latest Homebrew, and do this:

````
$: cd /usr/local/ # Or wherever you installed Homebrew.
$: git checkout 2b7b4b3 Library/Formula/qemu.rb
````
  * You need a special compiler for QEMU.  Install it like so:

````
$: brew install https://raw.github.com/Homebrew/homebrew-dupes/master/apple-gcc42.rb
````

  * QEMU also depends on pkg-config.  Install it like so:

````
$: brew install pkg-config
````

  * Install QEMU (Takes about 10 minutes on a MacBook Air)

````
$: brew install qemu --env=std --cc=gcc-4.2
````

  * To test QEMU, you need an RPi disk image and Linux kernel image (or roll your own if you are so bold).  This can be tested with the binaries [here](http://www.cnx-software.com/2011/10/18/using-raspberry-pi-as-an-internet-kiosk/), but here are the links for convenience:
    * [zImage](http://dl.dropbox.com/u/45842273/zImage)
    * [rootfs.ext2](http://dl.dropbox.com/u/45842273/rootfs-chromium.ext2.gz)
  * Put those files in a directory (unzipped) and boot them with:

````
$: qemu-system-arm -M versatilepb -cpu arm1176 -m 256 -hda rootfs-chromium.ext2 -kernel zImage -append "root=/dev/sda" -serial stdio
````

  * Login as "guest" with password "guest".


##References:

  * <http://igor.gold.ac.uk/~mas01mjy/wp/?p=95>
  * <http://www.rpiforum.net/forum/tutorials/article/16-a-raspberry-pi-emulated-environment-on-osx-lion/>
  * <https://github.com/mxcl/homebrew/issues/19904>