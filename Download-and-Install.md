## Singularity/Docker
We suggest to use [**Singularity**](https://sylabs.io/guides/3.7/user-guide/) or **Docker** to run your experiment in a reproducible environment. Another advantage is that you won't need any other dependency except Singularity or Docker themself!

### Singularity

You can download the singularity images of each version in the assets of the [release page](https://github.com/RitchieLabIGH/IRFinder/releases) or you can generate it using:

```
singularity build -F ./IRFinder docker://cloxd/irfinder:2.0 
```

Once you have the singularity image, you can use wherever you want (the only dependency is Singularity) with:

```
singularity run IRFinder --help

```

### Docker
To generate a Docker image:

```
docker pull cloxd/irfinder:2.0
```
To use it

```
docker run cloxd/irfinder:2.0 --help
```

Note that with docker you need to specify all the paths you want to mount, for example:

```
docker run -w $PWD -v $PWD:PWD cloxd/irfinder:2.0 --help
```
    
## Manual installation ([Releases](https://github.com/RitchieLabIGH/IRFinder/releases))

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
* SUPPA2 >= 2.30 ( If tou want to use the Diff RunMode )      


### Download

```
wget https://github.com/RitchieLabIGH/IRFinder/archive/refs/tags/v2.0-beta.tar.gz
tar -zxvf v2.0-beta.tar.gz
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
    
## Errors
    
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
