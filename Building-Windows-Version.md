64 bit Windows 7 or later

JAVA JDK 1.7 or later

Maven

NSIS

MinGW-w64

Msysgit


##Building on A Windows Host

Open the Bash shell from the Msysgit package

Download the sources from Github

    git clone -b develop https://github.com/markcullen/Kura_windows.git

Build the target specific files

    cd target-platform
    mvn clean install

Build the core components

    cd ../kura
    mvn -Dmaven.test.skip=true -f manifest_pom.xml -Pcan clean install
    mvn -Dmaven.test.skip=true -f pom_pom.xml -Pweb -Pwindows clean install


##Building on A Linux Host
