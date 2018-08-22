This step by step guide will help you compile and run the USC node on Linux.


## Pre-requisites
First of all, you will need to install

| Dependency | Details |
| --- | --- |
| [Git for Linux](https://git-scm.com/download/linux) | Download this Git command line tool |
| [Java 8 JDK](http://www.webupd8.org/2012/09/install-oracle-java-8-in-ubuntu-via-ppa.html) | Follow the steps to install Java. To check if the installation went correctly, check the version with the command: `java -version`. Then, as admin, modify `/etc/enviroment` adding `JAVA_HOME="/usr/lib/jvm/java-8-oracle"` |
| [IntelliJ IDEA Community](https://www.jetbrains.com/idea/download/#section=linux) | Install this Java IDE |

### Get external dependency
Clone [ulordj-thin](https://github.com/UlordChain/ulordj-thin). Go to `ulordj-thin/src/main/java/co/usc/ulord/hello/` and execute 

`$    sudo make`

the command in your terminal. This will create a `libCryptoHello.so` in `/usr/lib` directory.

Before you can launch IntelliJ IDEA, there is an important step. In your terminal move to `/Ulord-Sidechain` folder and run the command

`$    ./configure.sh`

This will download the external dependency (eg. ulordj-thin).
 

## Compiling and running the node
Now, clone [Ulord-Sidechain](https://github.com/UlordChain/Ulord-Sidechain) and launch IntelliJ IDEA. After launching the IDE, you should have a window similar to this.
![](https://user-images.githubusercontent.com/15224865/44448476-f507ed80-a61d-11e8-880c-3885c2d5a23e.png)

