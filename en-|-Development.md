KeeFox is open source and we encourage interested developers to build and maybe even contribute to the project.

Please feel free to add or improve any KeeFox features on a github fork. You can improve the chances of a pull request being accepted if you work on a feature that has a corresponding [issue](https://github.com/luckyrat/KeeFox/issues?sort=created&state=open). Look for something that interests you which is not already assigned to a developer but **is** assigned to a milestone (including "future"). Of course, it would be best to post a comment on the issue before getting started just in case someone else is already working on the feature you're interested in adding or improving.

If you don't see an issue for the feature or bug fix you'd like to develop please just post a new one and we can discuss any implications or details before you get started.

See also: [Github issue tracker](en-|-Github-Issue-Tracker)

If you are interested in validating the existing source code then please feel free and just ask in the forums or on github if you need any help understanding any aspect of the code.

## Building KeeFox

KeeFox is built using Visual Studio 2010. Free versions or the MSBuild command line utility should work but are unlikely to be as easy to get started with as the paid version of Visual Studio. You should be able to use newer versions of Visual Studio but any pull requests you submit for inclusion in the main project must work with Visual Studio 2010.

The projects and solution file are configured to ease the automatic build of the multiple components required to make KeeFox work.

You should read about the [different KeeFox components](en-|-Technical).

You can fork the source code from Github. We recommend reviewing the post-build tasks before building KeeFox.

The "Release" configuration and "ReleasePLGX" configuration are similar except:

1. "Release" will produce a KeePassRPC.DLL file during a KeePassRPC post-build event (permits debugging)

2. "ReleasePLGX" results in a KeePassRPC.PLGX file during a KeePassRPC post-build event

3. "ReleasePLGX" packages the necessary files into an XPI file during a "Firefox addon" post-build event

No other solution configurations are currently used.

VS2010 does not reliably run post-build events for projects where it determines that no relevant code has changed. JavaScript, XUL, etc. does not appear to be relevant so to ensure your XPI package is actually updated you will need to re-build.

The "Firefox addon" post-build task expects to find the command line version of ZipGenius 6 at "c:\Program Files (x86)\ZipGenius 6\zg.exe". You can modify the path, create a symlink, use an alternative command line zip utility or (if you're more interested in experimenting with KeePassRPC) just skip the XPI packaging step altogether.

## Version numbering

If you make changes to the KeePassRPC plugin you will need to increment the version number in a few places in order to ensure that your new version is installed correctly by the updated version of KeeFox.

To increment the version number in all locations look in:

* AssemblyInfo.cs: AssemblyFileVersion attribute

* KeePassRPCExt.cs: PluginVersion property

* install.rdf

* json.js: clientVersion - near the top of the file

The version number of KPRPC does not have to match that of KeeFox but it should not be higher.