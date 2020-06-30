# Welcome to the KeilMapTools wiki!

Here short guide about how to build your own KeilMapTools binaries!

### Prerequisites
* Visual Studio 2015 Express Edition
* [Boost 1.7.0](https://www.boost.org/users/history/version_1_70_0.html)
* [Swig 4.0.2 (deployed with packet)](https://sourceforge.net/projects/swig/files/swigwin/swigwin-4.0.2/)
* [Inno Setup](https://jrsoftware.org/isdl.php)

### Compile boost
1. Download folder and copy it in C:\boost\boost_1_70_0
2. [Set compiler options](https://msdn.microsoft.com/en-us/library/f2ccy3wt.aspx)
3. cd "C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC"
4. vcvarsall.bat x86_amd64
5. cd C:\boost\boost_1_70_0
6. bootstrap.bat
7. bjam toolset=msvc address-model=64 --build-type=complete --threading=multi variant=release link=static runtime-link=shared stage --stagedir=lib\win64\msvc\release -j8
8. bjam toolset=msvc address-model=64 --build-type=complete --threading=multi variant=debug link=static runtime-link=shared stage --stagedir=lib\win64\msvc\debug -j8

### Compile projects
1. Open solution and rebuild all (easy)





