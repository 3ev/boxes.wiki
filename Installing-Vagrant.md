You can install Vagrant and Virtualbox on OSX entirely from the command line, using [Homebrew](http://brew.sh/) and [Homebrew Cask](http://caskroom.io/).

####Install Homebrew

Docs: http://brew.sh/

```sh
$ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

####Install Homebrew Cask

Docs: http://caskroom.io/

```sh
$ brew update
$ brew install caskroom/cask/brew-cask
```

####Install Virtualbox

Docs: https://www.virtualbox.org/manual/UserManual.html

```sh
$ brew update
$ brew cask install virtualbox
```

####Install Vagrant

Docs: https://docs.vagrantup.com/v2/

```sh
$ brew update
$ brew cask install vagrant
```

####Install vagrant-vbguest plugin

Docs: https://github.com/dotless-de/vagrant-vbguest/

This plugins ensures VMs have the latest set of Guest Additions, to match the Virtualbox version you're using. It works automatically, with no configuration required.

```sh
$ vagrant plugin install vagrant-vbguest
```