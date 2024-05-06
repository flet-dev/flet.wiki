## Commands

Check what architectures are embedded into a library/executable - [file](https://www.unix.com/man-page/osx/1/file/):

```
file <library.dylib>
```

Check library/executable references - [otool](https://www.unix.com/man-page/osx/1/otool/):

```
otool -L <path-to-exec-or-library>
```

Merging static/dynamic libraries into a library or framework - [lipo](https://www.unix.com/man-page/osx/1/lipo/):

```
lipo -create <library1.dylib> <library2.dylib> ... -output <library>
```

Create `.xcframework` from multiple `.framework`s:

```
xcodebuild -create-xcframework \
  -framework ios-arm64/a.framework \
  -framework ios-arm64-simulator/a.framework \
  -output a.xcframework
```

Fix library references - [install_name_tool](https://www.unix.com/man-page/osx/1/install_name_tool/):

```
install_name_tool -change <old-reference> <new-reference> <library>
```

Fix library name:

```
install_name_tool -id @rpath/<name>.framework/<name> <name>
```

Check library exported functions - [nm](https://www.unix.com/man-page/osx/1/nm/):

```
nm -gU <library>
```