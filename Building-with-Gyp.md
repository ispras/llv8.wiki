First you need to check out and build our version of LLVM:
```
git clone https://github.com/ispras/llvm-for-v8.git
mkdir build-llvm
cd build-llvm
../llvm-for-v8/configure --enable-assertions --enable-optimized --disable-zlib
make -j8
sudo make install
```