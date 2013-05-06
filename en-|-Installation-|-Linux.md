Procedures to install and set up KeeFox on Linux.

# Debian, Ubuntu, Mint
## Install KeePass 2
KeePass 2 is available as the `keepass2` package. KeeFox requires version 2.19 or higher.

For Ubuntu Precise, the packaged version is too old, so you must first add the [KeePass 2 PPA](https://launchpad.net/~jtaylor/+archive/keepass). Add `ppa:jtaylor/keepass` to the software sources, either through the GUI or by running

    sudo add-apt-repository ppa:jtaylor/keepass

In [Ubuntu Quantal or later](http://packages.ubuntu.com/source/quantal/keepass2), and [Debian Wheezy or later](http://packages.debian.org/wheezy/keepass2), simply install the package from the repositories:

    sudo apt-get install keepass2

You probably also need to install the Mono compilers:

    sudo apt-get install mono-complete

## Install the Firefox extension
Install the [KeeFox Firefox extension](https://addons.mozilla.org/en-US/thunderbird/addon/keefox/) the usual way.

## Install the KeePassRPC plugin


## Install the Thunderbird extension
If you want to use KeeFox in Thunderbird, [do so now](en | Thunderbird).