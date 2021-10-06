For a non standard $portversion like this: `1.5.4~pl02` you need to adjust the `SOURCE_URI` and sometimes the `SOURCE_DIR`:

	`SOURCE_URI="https://www.gnu.org/software/xorriso/xorriso-${portVersion/\~/.}.tar.gz"`

SOURCE_DIR = xorriso-1.5.4 then:

	`SOURCE_DIR="xorriso-${portVersion/\~pl02/}"`

On x86_gcc2 if primary doesn't build (!x86_gcc2) then move binaries to `$prefix/bin` 
instead of `$binDir` `($prefix/bin/x86)` needs the adjustment in `BUILD()` too:

	commandBinDir=$binDir
	commandSuffix=$secondaryArchSuffix
	if [ "$targetArchitecture" = x86_gcc2 ]; then
		commandSuffix=
		commandBinDir=$prefix/bin
	fi

If libraries provide sonames declare them here and in `PROVIDES=""`:

	libVersion="0.1.1"
	libVersionCompat="$libVersion compat >= ${libVersion%%.*}"

	PROVIDES="
		fribidi$secondaryArchSuffix = $portVersion
		lib:libfribidi$secondaryArchSuffix = $libVersionCompat
		"

Sometimes you want the tools (commands in a subpackage, use `$commandSuffix` or `$secondaryArchSuffix` as needed:

	if [ -z "$secondaryArchSuffix" ]; the
		PROVIDES_tools="
			fribidi${secondaryArchSuffix}_tools = $portVersion
			cmd:fribidi$commandSuffix = $portVersion
			"
		REQUIRES_tools="
			fribidi$secondaryArchSuffix == $portVersion base
			"
	fi

Check in Terminal with `readelf -S $libname | grep debug` for debug info
If they are provided move them into a debug package:

	defineDebugInfoPackage roaraudio$secondaryArchSuffix \
		$libDir/libroar.so.$libVersion \
		$commandBinDir/roarbidir

	defineDebugInfoPackage libde265$secondaryArchSuffix \
		$libDir/libde265.so.$libVersion \
		"$(getPackagePrefix tools)"/bin/acceleration_speed \

This is needed as stated above if packages can't be build with gcc2 (`on x86_gcc2`):

	BUILD()
		runConfigure --omit-dirs binDir ./configure \
			--bindir=$commandBinDir

Sometimes `fixPkgconfig` alters the paths for the `pkgconfig` files, this is a fix for those:

	INSTALL()
		# fixPkgconfig
		if [ -n "$secondaryArchSuffix" ]; then
			sed -i 's,\/headers/x86,\/headers/x86/sunpinyin-2.0,g' \
				$prefix/$relativeDevelopLibDir/pkgconfig/sunpinyin-2.0.pc
		else
			sed -i 's,\/headers,\/headers/sunpinyin-2.0,g' \
				$prefix/$relativeDevelopLibDir/pkgconfig/sunpinyin-2.0.pc
		fi

		if [ -z "$secondaryArchSuffix" ]; then
			packageEntries tools \
				"$commandBinDir"
		fi