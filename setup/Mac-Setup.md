# Prerequisites
For this How-To it is assumed that the user is using MacOS Sierra. The following
packages need to be installed:
- git
- cmake
- java 

To install all of these we will use ```homebrew```
```
brew install git
brew install cmake
brew cask install java
```

# Install ST-Link software
ST-Microelectronics do not provide a MacOs installation on their website.
Fortunately there exists an alternative on GitHub/brew! It's a simple brew
install.
```
brew install stlink
which st-flash
```
Verify that the last command shows the location of the st-flash bin! If it does
not, consult the stlink README.md files on https://github.com/texane/stlink.

# Install OpenOCD
Go to https://github.com/gnuarmeclipse/openocd/releases and download the
appropriate macOS .pkg file. For example at the time of writing this the version
that I downloaded was ```gnuarmeclipse-openocd-osx-0.10.0-201701241841.pkg```.
Download this file and perform the usual macOS install. To verify that the
installaiton worked type
```bash
 /Applications/GNU\ ARM\ Eclipse/OpenOCD/0.8.0-201501181257/bin/openocd --version
 ```
or whatever version of OpenOCD you installed.
# Install/Setup the GNU ARM Toolchain
Go to [GNU ARM Embedded Toolchain](https://launchpad.net/gcc-arm-embedded) and
read the awesomeness that the GNU Project is doing for hardware development
available on GNU/Linux. To install the toolchain we will follow the
directions/recommendations listed under the GNU ARM Embedded Toolchain website.
Reading through their documentation it is stated many time **do not alter your
$PATH to support the toolchain**. Instead we do the following:
```bash
sudo mkdir -p /usr/local
cd /usr/local
https://launchpad.net/gcc-arm-embedded/5.0/5-2016-q3-update/+download/gcc-arm-none-eabi-5_4-2016q3-20160926-mac.tar.bz2
sudo tar xjf ~/Downloads/gcc-arm-none-eabi-5_4-2016q3-20160926-mac.tar.bz2
```


# Install Eclipse Neon IDE
For the whole development process we will be using Eclipse Neon.
```
cd ~/Downloads
wget http://eclipse.mirror.rafal.ca/oomph/epp/neon/R2a/eclipse-inst-mac64.tar.gz
tar -xvzf eclipse-inst-mac64.tar.gz
```
Within your ```~/Downloads``` you will see ```Eclipse Installer.app```.
Double-click this and it should start the installation. For now, I accepted the
default locations for everything on the install. Currently I am a MacOS n00b.
## Setup Eclipse...
If you need assistance please use our [Eclipse Setup
Guide](eclipse_setup.md)

# Notes
- If Eclipse complains about not having any room (0kB) on the device try this:
```
sudo ~/tmp/stlink/st-info --probe
```
Should show 0kB. If so open two terminals. The first terminal type:
```
sudo /usr/local/bin/openocd -f /usr/local/share/openocd/scripts/interface/stlink-v2.cfg -f /usr/local/share/openocd/scripts/target/stm32f1x.cfg
```
In the second terminal type:
```
telnet localhost 4444
>flash probe 0
>stm32f1x unlock 0
```
This happened with a brand new board from China. I guess it was a bad flash *shrug*
