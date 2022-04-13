If you want to start on a new port there are several ways to go, first check [haikuports](https://github.com/haikuports/haikuports) for existing recipes if the port you are looking into doesn't already exists.

There multiple build systems around like, `configure, cmake, meson, python, rust ...` I'll try to add some information as I go along

## Preperations
First thing I do is try a build in Terminal before I start writing a recipe.

Pull the sources archive from the net and extract to where you want them to go (I got a wip directory which I use for this).

Make sure you are working from the extracted directory in Terminal.

For this I also create a `destdir` directory in my `home` directory (used later on install time)
* `mkdir -p /boot/home/destdir`

If you are using 32bit you have a chance to use the older gcc2 compiler (default) or the newer (currently) gcc11 compiler.

You can switch in Terminal with:
* `setarch x86` (gcc11)

To switch back to gcc2 just exit:
* `exit`

To check your gcc version:
* `gcc -v`

## Configure steps
Check in the source if there is a `configure` script, if not and a `configure.ac` or `configure.in` script is included first run:
* `autoreconf -vfi` (this will create the `configure` script)

If there is a configure script (or has just been created with the previous command) then run:
* `configure --prefix=/boot/home/destdir` (will run the checks on dependencies - headers, libraries ...)

In case you get an error on missing dependencies (for instance missing libmad), most of them can be installed in Terminal with `pkgman install libmad_devel` (32bit and 64bit primary architecture) or `pkgman install libmad_x86_devel` (32bit secondary architecture)

Installing the devel package installs both the base and the develop package if not installed, and in case libmad needs extra packages those will be installed also)
* `configure --help` (shows you optional settings to pass to configure)

Once all dependencies have been fulfilled:
* `make`

You could run into parse errors or even missing dependencies for gcc2, in that case switch in Terminal to gcc11.

Not all libraries are ported to both primary and secondary architecture on 32bit.

Once make finishes run:
* `make install` (if the `--prefix` is given things will be installed in `/boot/home/destdir`)

## Cmake

## Meson