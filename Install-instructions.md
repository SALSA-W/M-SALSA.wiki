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

## Install Java version
The Java M-SALSA solution is designed using [Maven](https://maven.apache.org/).

The compilation of M-SALSA required:
- download and install [JDK 1.8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
- download and install [Maven](https://maven.apache.org/install.html)

The root folder where you decompress sources is labled as: `<decompressed_src_folder>`

After the installation on JDK and Maven, from the root folder `<decompressed_src_folder>`, you could perform the build of command line and web server using Maven command:

`mvn clean package`

After the build:
- the jar ready to be executed will be in folder `<decompressed_src_folder>\src\java\cli\target\`
- the war for web service will be in folder  `<decompressed_src_folder>\src\java\webui\target`

Visit [M-SALSA web page](http://salsa-w.github.io/M-SALSA/) for more informations about usage.

