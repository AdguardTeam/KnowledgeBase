---
title: Protection à l'échelle du système
sidebar_position: 9
---

À partir de la version 3.0, AdGuard Mini pour Mac introduit la _Protection à l’échelle du système_, une fonctionnalité qui bloque les publicités et les traqueurs non seulement dans Safari, mais aussi sur d’autres applications sur votre Mac.

Cette fonctionnalité est disponible pour les utilisateurs disposant d'une licence AdGuard. Vous pouvez [acheter la licence immédiatement](https://adguard.com/license.html) ou cliquer sur _Essayer gratuitement_ dans _Protection avancée_ pour démarrer un essai gratuit de 14 jours.

:::caution

_La protection à l’échelle du système_ est une fonctionnalité expérimentale. Cela peut ne pas fonctionner pour tout le monde en raison d'un [bogue non résolu du côté d'Apple](https://developer.apple.com/forums/thread/848364). Une fois que la fonctionnalité sera stable pour tout le monde, nous en ferons un élément central d'AdGuard Mini.

:::

La fonctionnalité ne marche pas correctement sur certaines versions de macOS, notamment **26.7.2** et **27.2**. Si vous êtes sous **macOS 26.0 et 27.0**, vous pouvez essayer la _Protection pour l'ensemble du système_ comme d'habitude. Notez que si la _Protection à l'échelle du système_ fonctionne correctement pour vous sur macOS 27.0, elle cessera très probablement de fonctionner après la mise à jour vers macOS 27.2. Gardez cela à l'esprit avant de procéder à la mise à jour de votre système.

Dans la version de publication, la _Protection à l'échelle du système_ est masquée par défaut. Pour l'afficher, allez dans _Paramètres_ → _Divers_ et activez _Afficher la protection à l'échelle du système (expérimental)_. La version bêta l'affiche toujours.

![Bouton d'activation/désactivation expérimental](https://cdn.adtidy.org/content/release_notes/ad_blocker/mini_for_mac/v3.0/swp-experimental-toggle.png)

## Comment ça marche

La _Protection à l'échelle du système_ repose sur le [**filtre d'URL**](https://developer.apple.com/documentation/networkextension/filtering-traffic-by-url) d'Apple, une API de filtrage système utilisée pour le filtrage du trafic à l'échelle du système. Voici comment cela fonctionne.

Tout d'abord, macOS vérifie une URL par rapport à un filtre de Bloom — un préfiltre stocké sur votre Mac qui se met à jour en arrière-plan. La plupart des adresses sont validées localement, sans aucune requête réseau pour la vérification elle-même.

Si le préfiltre trouve une correspondance possible, macOS demande un verdict au serveur d'AdGuard en utilisant Private Information Retrieval (PIR). Cette méthode permet à votre Mac de demander des données au serveur sans révéler l'adresse exacte qu'il a demandée. La requête ne peut pas être liée à votre compte ou à votre appareil. Si le serveur ne répond pas, la page se charge normalement.

Vous pouvez lire [une analyse détaillée de l'approche d'Apple en matière de filtrage à l'échelle du système](https://adguard.com/en/blog/apple-url-filter-system-wide-filtering-api.html) sur notre blog.

## Comment activer la Protection à l’échelle du système

Vous trouverez _Protection à l’échelle du système_ sous _Protection avancée_ dans l’application AdGuard Mini. Pour l'activer, activez le commutateur.

![Protection à l'échelle du système](https://cdn.adtidy.org/content/release_notes/ad_blocker/mini_for_mac/v3.0/system-wide-protection.png)

Lorsque vous activez pour la première fois la _Protection à l'échelle du système_, vous recevrez une requête pour installer le filtre d'URL sur votre ordinateur. Cliquez sur _Installer_, après quoi un message système apparaîtra demandant d'ajouter des configurations de filtrage. Il s'agit du comportement standard de macOS. AdGuard ne voit ni ne stocke aucune de ces données.

![La protection à l'échelle du système nécessite un filtre d'URL](https://cdn.adtidy.org/content/release_notes/ad_blocker/mini_for_mac/v3.0/install-screen.png)

Après avoir installé le filtre d'URL, la _Protection à l'échelle du système_ restera activée par défaut. Si vous souhaitez la désactiver, désactivez le commutateur _Protection à l'échelle du système_ dans _Protection avancée_.

Vous pouvez également cliquer sur le menu contextuel dans le coin supérieur droit (⋮) et sélectionner _Retirer le filtre d'URL_. Si vous souhaitez réinitialiser le filtre sans le supprimer pour dépanner des problèmes de connexion, choisissez _Réinitialiser le cache_.

Il est également possible de désactiver le filtre d'URL dans les _Paramètres système_ de votre Mac → _Réseau_ → _VPN et filtres_ → _Filtres et proxys_. Dans le menu _État_, remplacez _Activé_ par _Désactivé_. AdGuard Mini désactivera alors automatiquement la _Protection à l'échelle du système_.

## Niveaux de protection

Vous avez le choix entre trois niveaux de protection. _Essentiel_ est sélectionné par défaut.

- _Essentiel_ — bloque les pubs et les traqueurs
- _Sûr_ — bloque les pubs, les traqueurs, l'hameçonnage et les maliciels
- _Family_ — bloque les pubs, les traqueurs, l'hameçonnage, les maliciels et le contenu pour adultes

![Trois niveaux de protection](https://cdn.adtidy.org/content/release_notes/ad_blocker/mini_for_mac/v3.0/levels-of-protection.png)

## Dépannage

### La protection à l'échelle du système ne fonctionne pas sur macOS 27.2

Cela est causé par un [bogue non résolu du côté d'Apple](https://developer.apple.com/forums/thread/848364). En raison de cela, _la Protection à l’échelle du système_ est actuellement une fonctionnalité expérimentale. Il fonctionne sur macOS 26 et 27.0, mais peut ne pas fonctionner correctement sur macOS 27.2 bêta. Si vous utilisez une version antérieure de macOS, nous vous recommandons d'y rester jusqu'à ce qu'Apple corrige le bogue.

### La Protection à l’échelle du système ne fonctionne pas avec chaque application ou navigateur

La couverture dépend de la manière dont chaque application gère les requêtes réseau, donc certaines applications peuvent ne pas faire l'objet d'un filtrage. Il s'agit d'une limitation du côté d'Apple.

Les navigateurs basés sur Chromium, tels que Chrome, Edge, Opera et Brave, utilisent leur propre code réseau au lieu des frameworks d'Apple, le filtre d'URL ne peut donc pas vérifier leurs requêtes.

### La protection à l’échelle du système ne s’active pas

- **Votre Mac utilise une ancienne version de macOS.** Le filtre d'URL d'Apple nécessite macOS 26 Tahoe ou une version ultérieure. Sur les versions antérieures, le paramètre est désactivé et l'application vous demande de _Mettre à jour vers macOS Tahoe 26 ou une version ultérieure_.
- **Votre compte n’est pas pris en charge.** La _protection à l’échelle du système_ fonctionne uniquement avec le premier compte utilisateur créé sur un Mac. Si votre compte a été ajouté ultérieurement, le paramètre est désactivé et affiche _Non pris en charge sur ce compte Mac_. Consultez [Puis-je modifier l'ID utilisateur de mon compte Mac ?](/adguard-mini-for-mac/features/system-wide-protection/#can-i-change-my-mac-accounts-user-id) ci-dessous.
- **Le paramètre est masqué.** Dans la version de publication, la _Protection à l'échelle du système_ est masquée par défaut. Allez dans _Paramètres_ → _Divers_ et activez _Afficher la protection à l'échelle du système (expérimental)_.
- **Vous utilisez la version gratuite.** Pour utiliser la _Protection pour tout le système_, [achetez une licence AdGuard](https://adguard.com/license.html) ou cliquez sur _Essayer gratuitement_ dans _Protection avancée_ pour démarrer un essai gratuit de 14 jours.

### Puis-je modifier l'ID utilisateur de mon compte Mac ?

Oui. _La protection à l'échelle du système_ ne fonctionne qu'avec le premier compte utilisateur créé sur un Mac avec l'ID utilisateur (UID) 501. Si votre Mac possède plus d'un compte, ou si vous avez migré votre compte depuis un ancien Mac, votre UID peut être différent. Suivez les étapes ci-dessous pour vérifier votre UID et, si nécessaire, libérer le 501 et l'attribuer à votre compte.

:::warning

Il s'agit d'une opération avancée et risquée. Ne faites cela que si vous n'avez pas d'autre choix. Libérer l'UID 501 signifie supprimer un compte existant et en créer un nouveau depuis le Terminal. Si un problème survient, cela peut entraîner une perte de données permanente. Sauvegardez toutes les données de votre Mac avant de continuer.

:::

1. **Vérifiez votre UID actuel.** Ouvrez Terminal, tapez `id -u` et appuyez sur Retour. Si le résultat est 501, votre compte a déjà le bon UID. Vous n'avez rien d'autre à faire.

2. **Déterminez qui a l'UID 501.** Si votre UID n'est pas 501, exécutez cette commande :

    ```bash
    dscacheutil -q user -a uid 501 | grep -E '^(name|uid|gecos):'
    ```

   Cela affiche le nom d'utilisateur, l'UID et le nom complet de ce compte. Assurez-vous de n'avoir besoin d'aucun fichier qui s'y trouve, ou sauvegardez-les avant de continuer.

3. **Supprimez le compte avec l'UID 501.** Tout en étant connecté à votre propre compte administrateur, ouvrez _Paramètres système_ → _Utilisateurs et groupes_, sélectionnez le compte de l'étape 2 et supprimez-le. Lorsque macOS vous demande ce qu'il faut faire de son dossier de départ, choisissez _Enregistrer le dossier de départ dans une image disque_ — cela permet de conserver les fichiers du compte au cas où vous en auriez besoin plus tard.

4. **Créez un nouveau compte avec l'UID 501.** Exécutez la commande suivante en remplaçant `username` et `Name Surname` par les informations souhaitées :

    ```bash
    sudo sysadminctl -addUser username \
      -fullName "Name Surname" \
      -password - \
      -admin \
      -UID 501
    ```

   `-password -` permet au Terminal de vous demander le mot de passe de manière interactive ; `-admin` confère au nouveau compte des droits d'administrateur.

5. **Vérifiez la modification.** Connectez-vous au nouveau compte, puis vérifiez à nouveau l'UID : ouvrez Terminal, tapez `id -u` et appuyez sur Entrée. Le résultat devrait maintenant être 501.
