The `.zip` distribution of MuWire can be built reproducibly on some platforms.  Reproducible builds give you assurance that the binary you're getting is the same as the one you're building from source.

For example, from commit `a07ffe468f07d8dc62211feaaed7ee4274efb401` you should be able to build the exact same `MuWire-0.8.6.zip` file on Mac and Linux machines with English locale if you use JDK 11:

```
git clone https://github.com/zlatinb/muwire
cd muwire
git checkout a07ffe468f07d8dc62211feaaed7ee4274efb401
./gradlew clean assemble
```

Then to verify that the file checksum matches, execute
```
shasum -a 256 gui/build/distributions/MuWire-0.8.6.zip
```
The result should be:
```
cd711848687632479ac8920df62211176ad6764e84122f193ee94ad21d252ed0  gui/build/distributions/MuWire-0.8.6.zip
```

### If the checksum doesn't match

Please open an issue!  Unfortunately I am not able to test on every platform, so it is possible that some combination of system parameters may cause a variation in the build output.