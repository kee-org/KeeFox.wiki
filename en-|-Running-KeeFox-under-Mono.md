Q: Under Ubuntu 11.10 I tried to run KeePass.exe under the default mono install and got the following error message:

ERROR] FATAL UNHANDLED EXCEPTION: System.TypeLoadException: Could not load type 'KeePass.Program' from assembly 'KeePass, Version=2.1.8.23108, Culture=neutral, PublicKeyToken=0738eb9f132ed756'.

A: Ubuntu is not installing all the require pieces of mono by default. You will need to run

sudo apt-get install mono-complete 

and then KeePass.exe will work.