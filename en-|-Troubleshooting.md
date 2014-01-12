Try the getting started tutorial first: http://tutorial.keefox.org/part1 - check the help at the bottom of that page because it contains some basic troubleshooting advice that is not repeated here.

## KeeFox toolbar button says "Install KeeFox"

This suggests that KeeFox has been unable to automatically setup on your system.

First, try to find the setup page. KeeFox loads an orange setup page when it is first installed - this page helps you to easily setup the link between KeeFox and KeePass. Occasionally other Firefox add-ons or unusual configurations might prevent KeeFox from loading this page. It's possible that the page has been loaded in a different tab, in a different window or in a different tab group so have a good look around.

If you can't find the setup page try loading it directly by pasting one of the following URLs into your address/location bar:
* chrome://keefox/content/install.xul (for initial KeeFox setup on Microsoft Windows)
* chrome://keefox/content/install.xul?upgrade=1 (for upgrading KeeFox on Microsoft Windows)
* chrome://keefox/content/install_mono.xul (for initial KeeFox setup on Linux or Mac)
* chrome://keefox/content/install_mono.xul?upgrade=1 (for upgrading KeeFox on Linux or Mac)

If the setup page doesn't work for some reason, any error message displayed on the page might help but if not you'll probably want to read about how to perform a [manual setup](https://github.com/luckyrat/KeeFox/wiki/en-|-Getting-started#manual-installation). It's fairly straight forward but not as easy and quick as the automatic setup so if you manage to get KeeFox setup and working using the manual method, any tips you can post on the [forum](http://keefox.org/help/forum) to help us understand what situations require a manual setup would be appreciated.


## KeeFox toolbar button says "Launch KeePass"

KeeFox has found that the basic setup steps have been completed but there could still be other problems preventing the communication messages flowing between Firefox and KeePass. Some common things to look at include:
* Other security software such as anti-virus or firewall (KeeFox communicates on TCP port 12536 and 12546 by default)
* Other Firefox add-ons or KeePass plugins that break some part of KeeFox
* Are you running more than one instance of KeePass or have others that share your computer got KeePass open at the same time? If you are using a KeeFox version lower than 1.3, also see the "KeePassRPC is already listening for connections" section below.
* Make sure that you have exactly one KeePassRPC.plgx file in your KeePass program folder. KeeFox installs the plugin to a subfolder called "plugins" but KeePass will load any plugin it finds in either its own folder or any subfolder. So if you have manually tweaked the KeePass program folder you might have more than one plgx file installed, possibly an older version.

### Certificate problems

**This section only applies to KeeFox < 1.3:** If you have tried all the basic troubleshooting tips and still can't get KeeFox to see that KeePass is running, your Windows certificate store may require some maintenance. This seems to happen most frequently when moving accounts between computers or reinstalling windows.

The KeePassRPC plugin that KeeFox uses to communicate with KeePass automatically generates a security certificate which it uses to encrypt the communication between KeePass and KeeFox. If this certificate becomes invalid for any reason or does not match what KeePassRPC and KeeFox are expecting you will need to delete the certificate and reinstall KeeFox (so that it creates a new one).

Type "mmc.exe certmgr.msc" into the Windows 7 start menu (http://msdn.microsoft.com/en-us/library/ms788967.aspx has more detailed instructions). Then select the "Personal" group and the "Certificates" subgroup. In the main panel you need to delete the "KeePassRPC certificate for xyz" (where xyz is related to your computer name). Now reinstall KeeFox and go through the setup process to reestablish the secure connection to KeePass.

Further tips can be found by searching in the forum http://keefox.org/help/forum (and feel free to post your own tips here).

## KeePassRPC is already listening for connections

**KeeFox < 1.3:** This error message is new in KeeFox 1.3 but the same problem could occur in earlier versions - the only symptom is that the KeePassRPC plugin does not load - see the section below for ways to debug the problem to verify if it is related to the issues that cause this error message to appear in KeeFox 1.3 and above.

If you see this error message when you start KeePass, KeeFox will be unable to connect to KeePass to access your passwords.

These are the most likely explanations in decreasing order of likelihood:

1. You already have a version of KeePass running
2. Someone else logged into your computer already has a version of KeePass running
3. Firefox has blocked access to the port KeePassRPC needs (more detail below)
4. Another application on your machine is using one of the ports KeePassRPC requires (12536 and 12546)

To help diagnose the cause of the error, you may want to use the Windows 7 resource monitor tool's "network" tab or equivalent monitoring tools on your operating system.

If you need to run more than one instance of KeePass (such as for multiple users on the same machine), you'll need to configure each pair of KeePass and Firefox to [use a different port](en-|-Options-|-KPRPC-Port).

### Firefox port blocking

You can find out if Firefox has blocked the port by looking for an existing connection from Firefox back to itself. This is a rare behaviour where Windows and Firefox combine to establish a connection from and to the same port, essentially locking the port from being used by the KeePassRPC plugin.

Restarting Firefox will resolve this problem.

The problem is more likely to occur when Firefox is left open for a long period of time (probably hours) while KeePass is not open.

We know that the underlying cause is that the list of "dynamic ports" (also known as "[ephemeral ports](https://en.wikipedia.org/wiki/Ephemeral_port)") sometimes includes the two ports that KeePassRPC wants to use.

We do not know how common this configuration is (the Microsoft website says that it will be uncommon so at this stage we will not investigate potential workarounds). Please let us know if you suffer from this problem so we can try to narrow down the circumstances in which it can occur.

## Troubleshooting tips when a particular website does not get its login form filled in automatically:

1. Check that your KeePass entry is configured correctly. If in doubt, it is often easiest to log in to the site manually and save the password as a new entry.

2. Some websites use JavaScript to prevent automated form fillers from submitting your password to them. In some cases they provide an accessible alternative login page (they are required to do so by law in most countries). If you find this alternative login page you may be able to tell KeeFox to submit to the login form on that page rather than the usual JavaScript login form. Try disabling JavaScript or try submitting incorrect data to the form in order to reveal the URL of the accessible login form.

3. If all else fails, you should learn how to use the KeePass auto-type feature. This simulates the typing of keys on your keyboard so with appropriate use of tabs, spaces and other characters you may be able to submit a login through that method. 

Manual copy and paste or drag and drop from KeePass is always possible for the few extreme cases.

Please do let us know on the forum when you find sites that don't work. We'll definitely take a look into it and see if we can improve KeeFox in the future so that it works with even more sites. Unfortunately, we may not always be able to respond to each individual report.

## KeePass tells me that the plugin could not be loaded

When the KeePassRPC plugin does not get loaded correctly, there can be a variety of reasons, most of which will require you to upgrade (or sometimes downgrade) one or more of the components on your system.

### KeeFox 1.2.7 on Windows XP

You might be running an old version of the .NET Framework.

KeeFox 1.2.7 works only with .NET 3 and higher (which comes installed by default with Windows Vista and higher).

You can fix the problem by installing a newer version of the .NET framework from Microsoft's website or by downgrading KeeFox to 1.2.3 (or, if available, upgrading to KeeFox 1.3). You will also have to manually delete the KeePassRPC.plgx plugin from your KeePass plugins folder.

### Linux and Mac users

There are dozens of bugs that affect Mono and KeePass on these platforms. Unfortunately it is not even as straight forward as just installing the latest versions since Mono has a tendency to create new problems when it fixes old ones.

We try to work around as many bugs as possible and most stable versions of KeeFox will work just fine with the versions of Mono and KeePass that were available at the time of the KeeFox release. Getting an old version of KeeFox to work with a new version of KeePass and Mono (or vice versa) may be problematic.

Please make sure you have read the information on this wiki about running KeeFox on Linux/Mono.

### Debug the problem

If the above tips don't help, you can run KeePass from the command line / terminal with some extra parameters to enable some debug logging which may be useful to diagnose the problem (if you don't understand the output, you can post it for others to help with).

The following are the most useful:

--debug : This puts KeePass into debug mode. Sometimes this provides useful information but often it just outputs a generic and meaningless message.

--saveplgxcr : This makes KeePass output detailed information about why it was unable to build the plugin. KeePass will tell you where to find the file with the output.

## KeePassRPC plugin does not load (no error message is displayed)

If you are sure that the KeePassRPC.plgx file is in the correct location, there could be a rare problem preventing the plugin from being loaded by KeePass.

The most likely cause is that the plugin is already running elsewhere on the computer.

Using the "--KPRPCDebug" debug command line option can output more information about the problem to a location of your choosing. E.g.:

--KPRPCDebug=c:\temp\kprpc-debug.log