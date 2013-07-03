Try the getting started tutorial first: http://tutorial.keefox.org/part1 - check the help at the bottom of that page because it contains some basic troubleshooting advice that is not repeated here.

### KeeFox toolbar button says "Install KeeFox"

This suggests that KeeFox has been unable to automatically setup on your system.

First, try to find the setup page. KeeFox loads an orange setup page when it is first installed - this page helps you to easily setup the link between KeeFox and KeePass. Occasionally other Firefox add-ons or unusual configurations might prevent KeeFox from loading this page. It's possible that the page has been loaded in a different tab, in a different window or in a different tab group so have a good look around.

If you can't find the setup page try loading it directly by pasting one of the following URLs into your address/location bar:
* chrome://keefox/content/install.xul (for initial KeeFox setup on Microsoft Windows)
* chrome://keefox/content/install.xul?upgrade=1 (for upgrading KeeFox on Microsoft Windows)
* chrome://keefox/content/install_mono.xul (for initial KeeFox setup on Linux or Mac)
* chrome://keefox/content/install_mono.xul?upgrade=1 (for upgrading KeeFox on Linux or Mac)

If the setup page doesn't work for some reason, any error message displayed on the page might help but if not you'll probably want to read about how to perform a [manual setup](https://github.com/luckyrat/KeeFox/wiki/en-|-Getting-started#manual-installation). It's fairly straight forward but not as easy and quick as the automatic setup so if you manage to get KeeFox setup and working using the manual method, any tips you can post on the [forum](http://keefox.org/help/forum) to help us understand what situations require a manual setup would be appreciated.


### KeeFox toolbar button says "Launch KeePass"

KeeFox has found that the basic setup steps have been completed but there could still be other problems preventing the communication messages flowing between Firefox and KeePass. Some common things to look at include:
* Other security software such as anti-virus or firewall (KeeFox communicates on TCP port 12536 by default)
* Other Firefox add-ons or KeePass plugins that break some part of KeeFox
* Are you running more than one instance of KeePass or have others that share your computer got KeePass open at the same time? Such a configuration is not guaranteed to work but a search on the forum should result in several hints on how to make it work in most cases.
* Make sure that you have exactly one KeePassRPC.plgx file in your KeePass program folder. KeeFox installs the plugin to a subfolder called "plugins" but KeePass will load any plugin it finds in either its own folder or any subfolder. So if you have manually tweaked the KeePass program folder you might have more than one plgx file installed, possibly an older version.

If you have tried all the basic troubleshooting tips and still can't get KeeFox to see that KeePass is running, your Windows certificate store may require some maintenance. This seems to happen most frequently when moving accounts between computers or reinstalling windows.

The KeePassRPC plugin that KeeFox uses to communicate with KeePass automatically generates a security certificate which it uses to encrypt the communication between KeePass and KeeFox. If this certificate becomes invalid for any reason or does not match what KeePassRPC and KeeFox are expecting you will need to delete the certificate and reinstall KeeFox (so that it creates a new one).

Type "mmc.exe certmgr.msc" into the Windows 7 start menu (http://msdn.microsoft.com/en-us/library/ms788967.aspx has more detailed instructions). Then select the "Personal" group and the "Certificates" subgroup. In the main panel you need to delete the "KeePassRPC certificate for xyz" (where xyz is related to your computer name). Now reinstall KeeFox and go through the setup process to reestablish the secure connection to KeePass.

Further tips can be found by searching in the forum http://keefox.org/help/forum (and feel free to post your own tips here).


## Troubleshooting tips when a particular website does not get its login form filled in automatically:

1. Check that your KeePass entry is configured correctly. If in doubt, it is often easiest to log in to the site manually and save the password as a new entry.

2. Some websites use JavaScript to prevent automated form fillers from submitting your password to them. In some cases they provide an accessible alternative login page (they are required to do so by law in most countries). If you find this alternative login page you may be able to tell KeeFox to submit to the login form on that page rather than the usual JavaScript login form. Try disabling JavaScript or try submitting incorrect data to the form in order to reveal the URL of the accessible login form.

3. If all else fails, you should learn how to use the KeePass auto-type feature. This simulates the typing of keys on your keyboard so with appropriate use of tabs, spaces and other characters you may be able to submit a login through that method. 

Manual copy and paste or drag and drop from KeePass is always possible for the few extreme cases.