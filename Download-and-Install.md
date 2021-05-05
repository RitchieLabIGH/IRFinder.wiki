### Minimal System Requirements     
**OS**
* Linux distro (Compatibility on MacOS is NOT guaranteed. Windows is NOT supported, but you can [install Ubuntu on Windows 10](https://ubuntu.com/tutorials/ubuntu-on-windows#1-overview) ) 
* GLIBC >= 2.14
* GCC >= 4.9.0 

**Dependencies**
* Perl >= 5.0    
* STAR >= 2.4.0h   
* Samtools >= 1.4      
* Bedtools >= 2.20    
* Minimap2 >= 2.00 ( If you want to use Long RunMode) 
* SUPPA2 >= 2.30 and DESeq2 ( If tou want to use the Diff RunMode )      
    
### Download ([Releases](https://github.com/RitchieLabIGH/IRFinder/releases))
```
wget https://github.com/RitchieLabIGH/IRFinder/archive/refs/tags/v2.0-beta.tar.gz
tar -zxvf v2.0.0.tar.gz

```
In alternative, you can use the **Singularity image**

```
wget https://github.com/RitchieLabIGH/IRFinder/releases/download/v2.0-beta/IRFinder
singularity run IRFinder --help

```


### Installation  
On most machines, IRFinder can run out of box. 
You only need to give execution permissions to IRFinder scripts and you're ready to go

```
chmod -R a+x IRFinder-2.0.0/bin
``` 
   
### Compilation [suggested]   

An installation script allows a local or global installation of IRFinder
```
git clone https://github.com/RitchieLabIGH/IRFinder
cd ./IRFinder
```
For a global installation:
```
sudo ./install.sh
```
For a local installation
```
./install.sh local
```
To remove IRFinder globally or locally
```
sudo install.sh remove global
install.sh remove local
```
    
### Errors
    
**Error 1**
```
ReadBlockProcessor_CoverageBlocks.cpp:234:9: error: ‘NAN’ was not declared in this scope
```   
*Solution*:    
Please add a new line of
```
#include <cmath>
```
at the beginning of `includedefine.h` file. This forces the script to load `cmath` library where the value of `NAN` is defined. Then try to compile IRFinder again by
```
make clean
make
cp irfinder ../../bin/util
```
     
    
**Error 2**
```
/usr/bin/ld: cannot find -lm
```   
*Solution*:    
It suggests the compiler cannot find the math library.     
If you're using RHEL 6.x distros, you can check if `libm.a` or `libm.so` is inside `/usr/lib/x86_64-redhat-linux5E/lib64/` folder. If so, please open `Makefile` and change the line of
```
LDFLAGS_static := -static -static-libgcc
``` 
to
```
LDFLAGS_static := -static -static-libgcc -L/usr/lib/x86_64-redhat-linux5E/lib64/
```
For other distros, please first use    
```
sudo find / -type f -iname "libm.*"
``` 
to locate your math library. For example, if your `libm.*` is located inside the `/usr/lib/XXX` folder, please open `Makefile` and change the line of
```
LDFLAGS_static := -static -static-libgcc
``` 
to
```
LDFLAGS_static := -static -static-libgcc -L/usr/lib/XXX
```
Then you should be able to compile IRFinder by
```
make clean
make
cp irfinder ../../bin/util
```
    
       
**Error 3**
```
clang: error: unsupported option '-fopenmp'
```   
*Solution*:    
This is more likely to happen on MacOS. Unfortunately, we don't have much experience on MacOS. The suggestion would be to use a suitable GCC compiler instead of clang (make sure GCC is used to compile instead of Clang after installing GCC).    
