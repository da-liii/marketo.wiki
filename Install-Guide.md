### Archlinux
please read https://aur.archlinux.org/packages/marketo-git/ before (in case of dependency problems) 
```
yaourt -S marketo-git
```

### Ubuntu
**Note**: this only has been tested in Ubuntu15.10, and marketo do not support Ubuntu14.04 due to lack of some dependancies

You may install from [ppa](https://launchpad.net/~zhsj/+archive/ubuntu/marketo):
``` bash
sudo add-apt-repository ppa:zhsj/marketo
sudo apt update
sudo apt install marketo
```

or compile it yourself:
``` bash
git clone https://github.com/sadhen/libmdcpp.git
git clone https://github.com/sadhen/marketo.git

# install libmdcpp
sudo apt-get install g++ cmake libboost-regex-dev devscripts debhelper
dpkg-buildpackage -us -uc -b
sudo dpkg -i ../libmdcpp*deb

# install marketo
cd ../marketo
git submodule init
git submodule update
sudo apt install qt5-default libqt5webkit5-dev extra-cmake-modules libkf5i18n-dev libkf5coreaddons-dev libkf5xmlgui-dev libkf5texteditor-dev libkf5webkit-dev libkf5filemetadata-dev breeze
dpkg-buildpackage -us -uc -b
sudo dpkg -i ../marketo*deb
```

### OpenSUSE
You can find packaged marketo here: https://software.opensuse.org/package/marketo?search_term=marketo