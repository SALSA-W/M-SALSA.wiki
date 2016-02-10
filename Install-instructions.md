# How to install M-SALSA
Download M-SALSA code:
* [tar.gz](https://github.com/SALSA-W/M-SALSA/tarball/master)
* or [zip file](https://github.com/SALSA-W/M-SALSA/zipball/master)

On linux shell, from inside the folder where the tar.gz file is saved, extract its content:  
`tar -zxf SALSA-W-M-SALSA-ac6c549.tar.gz`

## Install c++ version
All the c++ code of M-SALSA can be found in `SALSA-W-M-SALSA-ac6c549/src/c++/`:  
`cd SALSA-W-M-SALSA-ac6c549/src/c++/`

To compile the source code use the `make` command:  
`make`

It will generate the M-SALSA executable. For more information on how to use M-SALSA visit [M-SALSA web page](http://salsa-w.github.io/M-SALSA/).

**NB:** in order to work properly you should have installed g++ compiler. Otherwise, you can modify the compiler by changing first line of `SALSA-W-M-SALSA-ac6c549/src/c++/Makefile`.

**NB2:** the defaults substitution matrices used by M-SALSA can be also find inside `SALSA-W-M-SALSA-ac6c549/src/c++/`. To work properly, M-SALSA requires that those matrices are stored in the same directory where M-SALSA executable is. If not, M-SALSA will not be able to find the defaults scoring matrices, therefore it will be always necessary for the user to specify the -scoringMatrix parameter when using M-SALSA. Visit [M-SALSA web page](http://salsa-w.github.io/M-SALSA/) for more informations.