Démarré avec KeeFox v 1.1, il y a un support(beta) pour Thunderbird (client mail) en plus de Firefox. C'est un travail en cours, donc nous attendons avec impatience des suggestions sur la manière de l'améliorer.

## Installation

Actuellement  l'installateur complet ne fonctionne pas dans Thunderbird. L'installer d'abord dans Firefox soit en utilisant les instructions de keefox.org ou ce manuel ou installer KeePassRPC manuellement.

Le même module complémentaire fonctionne à la fois pour Firefox and Thunderbird. Il peut être téléchargé depuis le [site des modules de Mozilla](https://addons.mozilla.org/fr/firefox/addon/keefox/) ou faire une recherche pour 'KeeFox' dans le gestionnaire de modules complémentaires dans Thunderbird.

IMPORTANT! Vous devez installer la même version à la fois dans Firefox et Thunderbird. La version du module Firefox/Thunderbird doit correspondre à la version du plugin KeePassRPC dans KeePass pour qu'ils puissent communiquer l'un avec l'autre.

## Réglage Initial

Si vous avez déjà des mots de passe sauvegardés dans Thunderbird, détruisez-les. SVP soyez sûr de connaître votre mot de passe avant de le supprimer! Les mots de passe peuvent être détruits en sélectionnant 'Outils > Options... > Sécurité > Mots de passe (onglet) > Mots de passe enregistrés...', puis cliquer 'Les supprimer tous'. (Il y a aussi un bouton 'Afficher les mots de passe' si vous ne pouvez vous douvenir de vos mots de passe.)

Actuellement les mots de passe doivent être saisis manuellement dans KeePass.

1. Create a new entry for each email account. You MUST have something in the 'URL' field of the 'Entry' tab. I would suggest the address for webmail access to your email account, but it can be anything. If it is left blank, KeeFox cannot find the additional URL's in the KeeFox tab.

2. Add the server host names for your email accounts to the 'URLs' tab (under the 'KeeFox' tab) for each entry. Most email accounts have an incoming server (ex. imap.gmail.com) and an outgoing server (ex. smtp.gmail.com). These host names can be found in Thunderbird by selecting 'Tools > Account Settings...'. The incoming server is listed on the 'Server Settings' for each account. The outgoing servers are listed under 'Outgoing Servers (SMTP)'. Also make sure to insert a URL in the "Entry > URL" field. Otherwise KeeFox ignores the entry.

## Usage

Start Thunderbird. (You will want to restart Thunderbird if you just did the initial setup above.) When Thunderbird starts, it should show a dialog box requesting the password for each account. Any matching passwords will be listed to choose from or there will be a message explaining that there were no matching passwords or KeePass is not open. Select the entry that you want to use and the password will automatically be entered.

## More Help

Search for known [issues](https://github.com/luckyrat/KeeFox/issues).

And, as always, you can ask questions and make suggestions on the [KeeFox Forum](https://discussions.zoho.com/keefox).
