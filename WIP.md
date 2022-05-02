## Bump sci-libs/geos to version 3.10.2, adding commandBinDir, build switched to cmake, add tools package

## Check if codeblocks can be build with wxgtk: https://github.com/haikuports/haikuports/pull/5009 (no luck so far)

### Bump sci-libs/libgeotiff to version 1.7.1 (changes merged, in the process added tools package, fixed testing, made some changes to sci-libs/proj

### Bump app-text/xpdf (look to see if a library can be build), version bump merged, shared libraries build are the ones that are linked in statically if doing a regular build (bump merged without shared libraries)

### Bump sci-libs/proj to 9.0.0 (changes merged)

Recipes deppending on proj:

-[x] sci-libs/libgeotiff-revbump (needed by gdal(302), update proj version in the recipe), new version around = 1.7.1

-[x] xygrib-revbump, needs patches for new proj version)

-[x] sci-libs/gdal-revbump (needed by opencv, update proj version in the recipe, `touch config.rpath` needed in BUILD), new version around = 3.4.2
 (fixes config.rpath missing, upstream moved also to cmake)

-[ ] sci-libs/gdal302