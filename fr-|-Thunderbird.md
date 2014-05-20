Démarré avec KeeFox v 1.1, il y a un support(beta) pour Thunderbird (client mail) en plus de Firefox. C'est un travail en cours, donc nous attendons avec impatience des suggestions sur la manière de l'améliorer.

## Installation

Actuellement  l'installateur complet ne fonctionne pas dans Thunderbird. L'installer d'abord dans Firefox soit en utilisant les instructions de keefox.org ou ce manuel ou installer KeePassRPC manuellement.

Le même module complémentaire fonctionne à la fois pour Firefox and Thunderbird. Il peut être téléchargé depuis le [site des modules de Mozilla](https://addons.mozilla.org/fr/firefox/addon/keefox/) ou faire une recherche pour 'KeeFox' dans le gestionnaire de modules complémentaires dans Thunderbird.

IMPORTANT! Vous devez installer la même version à la fois dans Firefox et Thunderbird. La version du module Firefox/Thunderbird doit correspondre à la version du plugin KeePassRPC dans KeePass pour qu'ils puissent communiquer l'un avec l'autre.

## Réglage Initial

Si vous avez déjà des mots de passe sauvegardés dans Thunderbird, détruisez-les. S'il vous plaît soyez sûr de connaître votre mot de passe avant de le supprimer! Les mots de passe peuvent être détruits en sélectionnant 'Outils > Options... > Sécurité > Mots de passe (onglet) > Mots de passe enregistrés...', puis cliquer 'Les supprimer tous'. (Il y a aussi un bouton 'Afficher les mots de passe' si vous ne pouvez vous souvenir de vos mots de passe.)

Actuellement les mots de passe doivent être saisis manuellement dans KeePass.

1. Créer une nouvelle entrée pour chaque compte email. Vous DEVEZ avoir quelque chose dans le champ 'URL' de l'onglet "Entrée". Je suggérerais l'adresse pour un accès par webmail à votre compte email, mais cela peut-être n'importe quoi. Si c'est laissé en blanc, KeeFox ne peut trouver l'URL additionnelle dans l'onglet 'KeeFox'.

2. Ajouter les noms d'hôtes des serveurs pour vos comptes email dans l'onglet 'URLs' (dans l'onglet 'KeeFox') pour chaque entrée. La plupart des comptes mail ont un serveur entrant (ex. imap.gmail.com) et un serveur sortant (ex. smtp.gmail.com). Ces noms d'hôtes peuvent être trouvés dans Thunderbird en sélectionnant 'Outils > Paramètres des comptes...'. Le seveur entrant est listé dans les 'Paramètres serveur' pour chaque compte. Les serveurs sortants sont listés dans 'Serveurs sortants (SMTP)'. Soyez également sûr d'insérer une URL dans le champ "Entrée > URL". Autrement KeeFox ignore l'entrée.

## Utilisation

Lancer Thunderbird. (Vous devrez redémarrer Thunderbird si vous venez juste de faire la configuration initiale ci-dessus.) Lorsque Thunderbird démarre, il devrait montrer une boîte de dialogue demandant le mot de passe pour chaque compte. Tous les mots de passe correspondants seront listés pour un choix ou il y aura un message expliquant qu'il n'y avait pas de mots de passe correspondants ou que KeePass n'est pas ouvert. Sélectionnez l'entrée que vous voulez utiliser et le mot de passe sera automatiquement entré.

## Plus d'aide

Rechercher pour des [problèmes connus](https://github.com/luckyrat/KeeFox/issues).

Et, comme toujours, vous pouvez poser des questions et faire des suggestions sur le [forum KeeFox](https://discussions.zoho.com/keefox).
