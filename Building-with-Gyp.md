## LLVM

First you need to check out and build our version of LLVM (_If you are familiar with the process, just build LLVM as usual_):
```
git clone https://github.com/ispras/llvm-for-v8.git
mkdir build-llvm
cd build-llvm
../llvm-for-v8/configure --enable-assertions --enable-optimized --disable-zlib
make -j8
sudo make install # Note: this installs the built version of llvm system-wide
```
You can in theory pass `--prefix` to configure or not install llvm at all and use it from the build directory, because all you need to build llv8 is the `llvm-configure` of this freshly built llvm in your `$PATH`.
But this makes the subsequent compilation of llv8 a bit more involved (the C++ compiler spews warnings-errors as it compiles LLVM headers).

## V8 (LLV8)

```
cd ../ # Return from llvm build directory.
make x64.debug -j9 i18nsupport=off gdbjit=off
```