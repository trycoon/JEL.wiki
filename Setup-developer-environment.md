_Here follows the steps I take to setup a complete developer environment._

## Development environment

Even though an advanced texteditor would do, we recommend the use of an [IDE](http://en.wikipedia.org/wiki/Integrated_development_environment) to manage, compile and debug all Java code. There are several good ones, and we have chosen Netbeans from Oracle. It supports several different platforms, have good support for Java but also clientside stuff like HTML and Javascript, and last but not least it's free under the GPL license.
  
[Download Netbeans here.](http://netbeans.org/downloads/) (Take the Java EE-version if you also should do clientside work)

If you still want to use an texteditor, we could recommend [Brackets](http://brackets.io/).


### Ubuntu

_Install Java 8_
```
sudo apt-get update
sudo apt-get install python-software-properties
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-installer
```

_Various softwares_
```
sudo apt-get install git-core curl build-essential openssl libssl-dev nodejs ruby
npm install -g n
n stable
npm install -g yo
npm install -g generator-angular
```

_Checkout JEL from Git_
```
mkdir jel && cd jel
git clone git://github.com/trycoon/JEL.git .
```
***

### Mac OS X
[TDB]
http://www.mkyong.com/java/how-to-set-java_home-environment-variable-on-mac-os-x/


***

### Windows
[TDB] Any takers?


***

Missing any system?