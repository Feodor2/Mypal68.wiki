## 1. Hardware
   8gb RAM minimum

## 2. Software

### 2.1 System
   windows 7 x64 required

### 2.2 Git
  Download at https://git-scm.com/ and install, or may take portable.\
  Execute these commands:
*  git config core.autocrlf false
*  git config core.eof lf

### 2.3 Visual Studio or EWDK
I do not like regular Visual Studio, with its junk and onlineness requirement, so i do not use it. Good Microsoft cares for me too, and made available good build tools without junk. They are in the iso file, and ready for usage anywhere, no need to do install. Download, unpack or mount iso.[EWDK for Windows 10, version 1809](https://download.microsoft.com/download/9/F/9/9F9F709B-C0E6-4B89-90C2-CDE3059C61CF/EWDK_rs5_release_svc_prod2_17763_190129-1747.iso)

### 2.4 DirectX SDK
Download [june 2010](https://archive.org/details/dxsdk_jun10) and install

### 2.5 Mozilla build tools
I use version [3.2](https://ftp.mozilla.org/pub/mozilla/libraries/win32/MozillaBuildSetup-3.2.exe). You are to craft own bat file for use with alternate compiler. Write your actual paths there and put inside mozilla-build folder

### 2.6 Nasm

### 2.7 Cmake

### 2.8 Rust
   Since 68.13 I went to rust 1.45, and now - [1.62](https://github.com/user-attachments/files/26712287/0001-rust162.patch)
 also this stage is the most diffcult one, in addition the stupid shim cmake refuses to work with ewdk and
   also to be fixed. So far can take regular rust to build version for win7 and vista may be too, anyway to have win7 machine for building. 

   You are to build own rust compiler, and x64 required
   I have built x86 rust first but it fails with out of memory on mypal building.
   So build both x86 and x64 rusts.
   Building the rust such a hassle.
   I used the same build tools as for the old mypal (mozilla-build and ewdk, notice that 1.62 requires newer cl 19.29.30140)
   also cmake is required - i took version 3.21.3 CMake suite maintained and supported by Kitware (kitware.com/cmake). 

### 2.8.1 Get source and config
*    git clone https://github.com/rust-lang/rust
*    git checkout 1.62.1
*    git submodule init
*    git submodule update

   The config inside the "config.toml"

   My set is:

   [llvm]\
   ninja = false\
   targets = "X86"\
   experimental-targets = ""\
   [build]\
   build = "i686-pc-windows-msvc"\
   host = "i686-pc-windows-msvc"\
   target = "i686-pc-windows-msvc"\
   build-dir = "b:/rust/build"\
   docs = false\
   extended = true\
   tools = ["cargo", "rustfmt"]

### 2.8.2 Cargo patch
   It has very annoying such a checksum feature.
   If to make change and any change, remove redundant space for example it fails to build with complains about checksum.
   Formerly have to do the stupid job for fix these checksums.
   So patch it [0002-cargo.patch](https://github.com/user-attachments/files/26713132/0002-cargo.patch)
   Without it will fail to build because I do not care about checksums anymore 

### 2.8.3 Rust building
   Put my rust patch in the rust src dir and apply it
   under mozilla-build launch "python x.py"
   It begins downloads a bunch of files
   Builds something then again downloads another bunch and so ans so...
   So the internet connection required all the way, to bother how to prevent this behavior.
   Now you have x86 rust and the part of it is needed later
   Change in the rust config all "i686" to "x86_64"
   Build x64 rust by "python x.py" again
   
### 2.8.4 Make install

   Complete rust compiler will be inside "build\x86_64-pc-windows-msvc\stage2"
   I have copied it in the "C:\dev\rust135" and added "C:\dev\rust135\bin" into the path
   "cargo.exe" is required also but not built, take it from regular rust and put inside the "C:\dev\rust135\bin"
   Pay attention the "cargo" in the rust is like the "make"  in 'c' languages.
   Then copy content of "build\i686-pc-windows-msvc\stage2\lib\rustlib" to the "C:\dev\rust135\lib\rustlib"
   Consider the instalation is complete.
   Add to the path "C:\dev\rust135\bin"

### 2.9 cbindgen

   This rust program also required

1. git clone https://github.com/eqrion/cbindgen
2. go to cbindgen
3. git checkout v0.20.0
4. cargo build
5. Add to the path

### 2.10 clang-cl

   Take it x86_64-pc-windows-msvc version [9.0.1](https://github.com/llvm/llvm-project/releases/download/llvmorg-9.0.1/LLVM-9.0.1-win64.exe)
   Strange but there was missed "llvm-config.exe" so take it from rusts "build\x86_64-pc-windows-msvc\llvm\bin"
   Don't forget to add to the path

## 3. Building

   Almost the same as the old mypal
   default [.mozconfig](https://github.com/Feodor2/Mypal68/files/14795456/default.mozconfig.txt)
