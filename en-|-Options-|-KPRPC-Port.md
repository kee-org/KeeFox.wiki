

KeePassRPC (KPRPC) is the plugin that enables communication between Firefox (the KeeFox add-on) and KeePass Password Safe.

You can change the network port that KPRPC and Firefox communicate on. This can be useful if you need to run multiple KeePass and Firefox instances on the same computer.

First, go to KeeFox options and select the Advanced tab, then enter a suitable number into the "Communicate with KeePass using this TCP/IP port" box.

If the port is not set, or set to an invalid number, the default of 12536 will be used.

The second step is to tell KeePassRPC that you want to use that particular port. You can either...

1) Find your [KeePass configuration file](http://keepass.info/help/base/configuration.html) and set the port in that file - (while KeePass is closed) insert the following to the <Custom> element:

<Item>

    <Key>KeePassRPC.connection.port</Key> <Value>00000</Value>

</Item>

2) Pass a command line parameter to KeePass:

e.g. KeePass.exe -KeePassRPCPort:00000

NB: In some circumstances you can get away without the second step but it will inevitably lead to confusion when KeeFox suddenly stops working or starts communicating with a different KeePass instance so it is highly recommended that you do change it.
