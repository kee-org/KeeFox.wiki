Note: Certaines versions de Mono 3.x sont incapables de faire fonctionner aucun des plugins de KeePass donc KeeFox ne peut fonctionner avec ces versions. Les dernières versions 3.x fonctionnent bien, tout comme les versions 2.10.x.

Q: Sous Debian/Ubuntu/Mint, J'ai installé le paquet keepass2. Après l'installation de KeeFox, j'ai l'erreur suivante :
````
The following plugin is incompatible with the current KeePass version:
/usr/lib/keepass2/KeePassRPC.plgx
Have a look at the plugin's website for an appropriate version.
````

A: Vous devez installer le compileur mono et une librairie pour que KeePass puisse compiler le plugin.
````
sudo apt-get install mono-dmcs libmono-system-management4.0-cil libmono-system-numerics4.0-cil
````
Alternativement, Vous pouvez installer tous les paquets de mono.
````
sudo apt-get install mono-complete
````

----
Q: Sous Ubuntu 11.10 j'ai essayé de faire fonctionner KeePass.exe avec l'installation par défaut de mono et j'ai eu le message d'erreur suivant:
````
ERROR] FATAL UNHANDLED EXCEPTION: System.TypeLoadException: Could not load type 'KeePass.Program' from assembly 'KeePass, Version=2.1.8.23108, Culture=neutral, PublicKeyToken=0738eb9f132ed756'.
````
A: Ubuntu n'installe pas tous les éléments requis de mono par défaut. Vous allez devoir exécuter
````
sudo apt-get install mono-complete 
````
et alors KeePass.exe fonctionnera.