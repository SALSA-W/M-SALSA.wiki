# How to install M-SALSA
Download M-SALSA code:
* [tar.gz](https://github.com/SALSA-W/M-SALSA/tarball/master)
* or [zip file](https://github.com/SALSA-W/M-SALSA/zipball/master)

On linux shell, from inside the folder where the tar.gz file is saved, extract its content:  
`tar -zxf <compressed_file>`

Previous command will generate the folder `SALSA-W-M-SALSA-<commit_information>`: in this page we use the convention of calling such a folder as `<decompressed_folder>`.

## Install c++ version
All the c++ code of M-SALSA can be found in `<decompressed_folder>/src/c++/`:  
`cd <decompressed_folder>/src/c++/`

To compile the source code use the `make` command:  
`make`

To install M-SALSA:  
`sudo make install`

To remove M-SALSA:  
`sudo make uninstall`

**NB:** in order to work properly you should have installed g++ compiler. Otherwise, you can modify the compiler by changing first line of `<decompressed_folder>/src/c++/Makefile`.

## Install Java version
The Java M-SALSA solution is designed using [Maven](https://maven.apache.org/).

The compilation of M-SALSA requires to:
- download and install [JDK 1.8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
- download and install [Maven](https://maven.apache.org/install.html)

After JDK and Maven installation, from the root folder (`<decompressed_folder>`), you can build both the command line version and web server of M-SALSA by using Maven command:  
`mvn clean package`

After the build:
- the jar will be in folder `<decompressed_folder>/src/java/cli/target/`
- the war for web service will be in folder `<decompressed_folder>/src/java/webui/target`

Visit [M-SALSA web page](http://salsa-w.github.io/M-SALSA/) for more informations about usage of those two files.

