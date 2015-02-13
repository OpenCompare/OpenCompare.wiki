Complete project installation on Debian
=======================================

Getting and installing the tools
--------------------------------

### Git (Versionning management)

    # apt-get install git

### PCM project from github

    $ git clone https://github.com/gbecan/PCM.git

### Maven (Continuous integration server)

    # apt-get install maven2

### IntelliJ IdealC (IDE) 

    $ cd $DEST_FOLDER
    $ wget http://download.jetbrains.com/idea/ideaIC-13.1.6.tar.gz
    $ tar xzvf idealC-13.1.6.tar.gz

### Play2

    $ cd $DEST_FOLDER
    $ wget http://downloads.typesafe.com/typesafe-activator/1.2.10/typesafe-activator-1.2.10-minimal.zip
    $ unzip typesafe-activator-1.2.10-minimal.zip
    $ cd activator-1.2.10-minimal
    $ chmod a+x activator

### Java runtime 7 JRE

    # apt-get install openjdk-7-jre

### Java runtime 8 JRE (prefered)

    # echo oracle-java8-installer shared/accepted-oracle-license-v1-1 select true | sudo /usr/bin/debconf-set-selections
    # sudo apt-get install oracle-java8-installer

Environnement configuration
---------------------------

In the file *~/.profile* (create it if it does’nt exist), append at the
end of the file :

    M2_HOME="/usr/share/maven2"
    PLAY2_HOME="$DEST_FOLDER/activator-1.2.10-minimal"
    # set PATH so it includes user's private bin if it exists
    if [ -d $M2_HOME ] ; then
    export PATH="$M2_HOME:$PATH"
    fi
    if [ -d $PLAY2_HOME ] ; then
    export PATH="$PLAY2_HOME:$PATH"
    fi

Finally, source it :

    $ source ~/.profile

Launching
---------

    $ cd $DEST_FOLDER/kevoree-modeling-framework
    $ mvn clean install
    $ cd ../PCM/org.diverse.PCM
    $ mvn clean install

if errors with java runtime 7 -\> forced version to 1.7 :

    $ mvn clean install -Dmaven.compiler.target=1.7 -Dmaven.compiler.source=1.7

Unit Tests
----------

    $ cd $DEST_FOLDER/PCM/org.diverse.PCM
    $ git pull
    $ mvn test -Dtest=WikipediaMinerTest
    $ mvn test -Dtest=ParserTest

if errors with java runtime 7 -\> forced version to 1.7 :

    $ mvn test [...] Dmaven.compiler.target=1.7 -Dmaven.compiler.source=1.7

Information
===========

### PCMs examples on the wiki

-   <http://en.wikipedia.org/wiki/Comparison_of_Intel_processors>

-   <http://en.wikipedia.org/wiki/Comparison_of_BitTorrent_clients>

-   <http://en.wikipedia.org/wiki/Comparison_of_audio_player_software>

### Materials

Wikipedia PCMs list are located on the project resources folder

-   <http://github.com/gbecan/PCM/blob/master/org.diverse.PCM/org.diverse.PCM.io.Wikipedia/ressources/list-of-PCMs.txt>

