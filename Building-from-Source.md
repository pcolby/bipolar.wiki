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

## Windows
### MinGW
### MSVC