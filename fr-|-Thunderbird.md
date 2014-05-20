Démarré avec KeeFox v 1.1, il y a un support(beta) pour Thunderbird (client mail) en plus de Firefox. C'est un travail en cours, donc nous attendons avec impatience des suggestions sur la manière de l'améliorer.

## Installation

Actuellement  l'installateur complet ne fonctionne pas dans Thunderbird. L'installer d'abord dans Firefox soit en utilisant les instructions de keefox.org ou ce manuel ou installer KeePassRPC manuellement.

Le même module complémentaire fonctionne à la fois pour Firefox and Thunderbird. Il peut être téléchargé depuis le [site des modules de Mozilla](https://addons.mozilla.org/fr/firefox/addon/keefox/) ou faire une recherche pour 'KeeFox' dans le gestionnaire de modules complémentaires dans Thunderbird.

IMPORTANT! Vous devez installer la même version à la fois dans Firefox et Thunderbird. La version du module Firefox/Thunderbird doit correspondre à la version du plugin KeePassRPC dans KeePass pour qu'ils puissent communiquer l'un avec l'autre.

## Réglage Initial

Si vous avez déjà des mots de passe sauvegardés dans Thunderbird, détruisez-les. SVP soyez sûr de connaître votre mot de passe avant de le supprimer! Les mots de passe peuvent être détruits en sélectionnant 'Outils > Options... > Sécurité > Mots de passe (onglet) > Mots de passe enregistrés...', puis cliquer 'Les supprimer tous'. (Il y a aussi un bouton 'Afficher les mots de passe' si vous ne pouvez vous souvenir de vos mots de passe.)

Actuellement les mots de passe doivent être saisis manuellement dans KeePass.

1. Créer une nouvelle entrée pour chaque compte email. Vous DEVEZ avoir quelque chose dans le champ 'URL' de l'entrée. Je suggèrerais l'adresse pour un accès par webmail à votre compte email, mais cela peut-être n'importe quoi. Si c'est laissé en blanc, KeeFox ne peut trouver l'URL additionnelle dans l'entrée KeeFox.

2. Add the server host names for your email accounts to the 'URLs' tab (under the 'KeeFox' tab) for each entry. Most email accounts have an incoming server (ex. imap.gmail.com) and an outgoing server (ex. smtp.gmail.com). These host names can be found in Thunderbird by selecting 'Tools > Account Settings...'. The incoming server is listed on the 'Server Settings' for each account. The outgoing servers are listed under 'Outgoing Servers (SMTP)'. Also make sure to insert a URL in the "Entry > URL" field. Otherwise KeeFox ignores the entry.

## Utilisation

Lancer Thunderbird. (Vous devrez redémarrer Thunderbird si vous venez juste de faire la configuration initiale ci-dessus.) Lorsque Thunderbird démarre, il devrait montrer une boîte de dialogue demandant le mot de passe pour chaque compte. Tous les mots de passe correspondants seront listés pour un choix ou il y aura un message expliquant qu'il n'y avait pas de mots de passe correspondants ou que KeePass n'est pas ouvert. Sélectionnez l'entrée que vous voulez utiliser et le mot de passe sera automatiquement entré.

## Plus d'aide

Rechercher pour des [problèmes connus](https://github.com/luckyrat/KeeFox/issues).

Et ,comme toujours, vous pouvez poser des questions et faire des suggestions sur le [forum KeeFox](https://discussions.zoho.com/keefox).
