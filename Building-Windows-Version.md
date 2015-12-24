##Building on A Windows Host

The host system should be running 64 bit Windows 7 or later, and the following tools must be installed.

####JAVA JDK 1.7 or later

---

####Maven 3.0.5
Details of the Maven project are available on their website at https://maven.apache.org.

The required file can be downloaded from here:  
><http://archive.apache.org/dist/maven/maven-3/3.0.5/binaries/apache-maven-3.0.5-bin.zip>

Unpack the .zip file into \Program Files, add the \Program Files\apache-maven-3.0.5\bin directory to the PATH, and create an M2_HOME environment variable set to \Program Files\apache-maven-3.0.5.

Check maven is installed and working  
>mvn -version

NB: It is important to use version 3.0.5 as there are some plugin compatibility issues with later versions.

---

####NSIS
NSIS is an open source project designed to build Windows installer packages.

More details are available on the project website at <http://nsis.sourceforge.net/Main_Page>

---

####Msysgit

From the Git entry on the start menu open, Git Bash to get a bash shell.

Download the sources from Github.

    git clone -b develop https://github.com/markcullen/Kura_windows.git

Build the target specific files

    cd target-platform
    mvn clean install

Build the core components

    cd ../kura
    mvn -Dmaven.test.skip=true -f manifest_pom.xml -Pcan clean install
    mvn -Dmaven.test.skip=true -f pom_pom.xml -Pweb -Pwindows clean install


##Building on A Linux Host
