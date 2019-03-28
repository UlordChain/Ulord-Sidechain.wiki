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

OR run the following command


`$    ./configure.sh`

This will download the external dependency (eg. ulordj-thin).
 

## Compiling and running the node
Now, clone [Ulord-Sidechain(Older version)](https://github.com/UlordChain/Ulord-Sidechain) or [USC-2(New Version)](https://github.com/UlordChain/ulord-sidechain-2) if you want to run the next generation of Ulord-Sidechain, and launch IntelliJ IDEA. After launching the IDE, you should have a window similar to this.

![](https://user-images.githubusercontent.com/15224865/44448476-f507ed80-a61d-11e8-880c-3885c2d5a23e.png)

* Click on _Import Project_
* Browse _Ulord-Sidechain_ directory and select `build.gradle` and click _Ok_

![](https://user-images.githubusercontent.com/15224865/44448831-04d40180-a61f-11e8-8027-16aee1647526.png)

* Within the dialog select _Use default Gradle wrapper_ and click _Finish_. It will take some time to load.

![](https://user-images.githubusercontent.com/15224865/44448931-4e245100-a61f-11e8-95e2-abaf97154983.png)

* Now, click on _View->Tool Windows->Gradle_, on the window on the right click on the _Sync_ button as shown in the following figure. This will sync all the external dependencies required for the Ulord-Sidechain project.

![](https://user-images.githubusercontent.com/15224865/44449021-8a57b180-a61f-11e8-940b-14004274f5fb.png)

At this point, the project has all its dependencies downloaded. Now, you will have set Build/Run configuration.


## Build/Run configuration
Create a new configuration profile to run the node from IDEA. This can be done by clicking on _Run->Edit Configurations_ as shown in the following figure.

![](https://user-images.githubusercontent.com/15224865/44449148-e8849480-a61f-11e8-96aa-27bbbeb32b96.png)

Then set the options as shown below.

![](https://user-images.githubusercontent.com/15224865/44449180-018d4580-a620-11e8-9ee0-1a1636db5b43.png)

* Main Class: `co.usc.Start`
* VM options: `-Dusc.conf.file=ulord-testnet.conf`
* Working directory: `/path-to-code/Ulord-Sidechain`
* Use classpath of module: `uscj-core_main`
* JRE need to be set as: `Default (1.8 - SDK of 'uscj-core_main' module)`


The last step is to open `/Ulord-Sidechain/uscj-core/build.gradle` file and then right click on `task generateResources` and click `Run`. This will generate `build-info.properties` file.

Conratulations! Now, you are ready to build and run your node.

***

Next, [configure your node.](https://github.com/UlordChain/Ulord-Sidechain/wiki/Ulord-Sidechain-node-Configuration)
