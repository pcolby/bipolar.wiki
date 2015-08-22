Bipolar supports out-of-source builds on all supported platforms.

## Linux
```bash
mkdir -p <build-directory>
pushd <build-directory>
qmake -r -Wall -Wlogic -Wparser CONFIG+=debug_and_release <source-directory>
make all
make check
popd
```

## MacOS
```bash
mkdir -p <build-directory>
pushd <build-directory>
qmake -r -Wall -Wlogic -Wparser CONFIG+=debug_and_release <source-directory>
make all
make check
make -C pkg/osx dmg
popd
```

## Windows
### MinGW
```sh
mkdir -p <build-directory>
pushd <build-directory>
qmake -r -Wall -Wlogic -Wparser CONFIG+=debug_and_release <source-directory>
mingw32-make.exe all
mingw32-make.exe check
mingw32-make.exe -C pkg/nsis nsis
popd
```
### MSVC
```sh
mk <build-directory>
pushd <build-directory>
qmake -r -Wall -Wlogic -Wparser CONFIG+=debug_and_release <source-directory>
nmake.exe all
nmake.exe check
pushd pkg/nsis
namke.exe nsis
popd
popd
```