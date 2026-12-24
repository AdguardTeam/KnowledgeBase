---
title: Comment rajuster le blocage des annonces dans les applications sous iOS 27
sidebar_position: 6
---

:::info

Cet article parle de AdGuard pour iOS, un bloqueur de contenus multifonctionnel qui protège votre appareil au niveau du système. Pour voir directement comment tout fonctionne, [téléchargez l’application AdGuard](https://agrd.io/download-kb-adblock).

:::

Même si la [Protection DNS](/adguard-for-ios/features/dns-protection/) est activée, vous pouvez parfois rencontrer des pubs dans des applications et des navigateurs autres que Safari. Sur les appareils fonctionnant sous iOS 27 ou ultérieur avec une implémentation DNS _AdGuard_ en mode _SplitTunnel_, la fonctionnalité système _Connectivity Assist_ peut interférer avec la protection DNS.

Comme il s’agit d’un problème connu, AdGuard affiche de manière proactive un avertissement ponctuel — **Connectivity Assist peut affecter le blocage des publicités** — lorsque toutes les conditions suivantes sont remplies :

- L’appareil fonctionne sous iOS 27 ou une version ultérieure
- La _Protection DNS_ est activée
- _L'implémentation du DNS_ est règlée sur _AdGuard_
- Le _mode Tunnel_ est réglé sur _Split_
- L’avertissement n’a jamais été montré ni rejeté auparavant

![Avertissement Connectivity Assist](https://cdn.adtidy.org/content/kb/ad_blocker/iOS/connectivity-assist-warning-new.png)

Cette alerte peut apparaître sur l’écran principal, l’écran _Protection_ ou l’écran de _Protection DNS_. Cela ne fait qu’évoquer un conflit potentiel : iOS empêche les applications tierces de lire les interrupteurs système, donc AdGuard ne peut pas détecter si _Connectivity Assist_ est réellement activé. Si vous avez déjà fermé la boîte de dialogue, elle n’apparaîtra plus.

:::note

Le blocage des publicités dans Safari peut continuer à fonctionner normalement même lorsque les publicités apparaissent dans d’autres applications. Safari utilise des règles de blocage de contenu directement dans le navigateur, qui fonctionnent indépendamment de la Protection DNS et ne sont pas affectées par le routage réseau.

:::

## Qu'est-ce que Connectivity Assist et pourquoi c’est important

Dans iOS 27, Apple a renommé _Wi-Fi Assist_ en _Connectivity Assist_ et l’a déplacé dans _Paramètres_ → _Wi-Fi_. Lorsqu’elle est activée, elle permet à votre appareil d’utiliser les données mobiles pour compléter le Wi-Fi lorsque la connexion sans fil est lente ou instable.

Ce mécanisme entre en conflit direct avec la Protection DNS. Lorsqu’une application demande un domaine publicitaire via Wi-Fi, la requête atteint le tunnel local d’AdGuard et est bloquée comme prévu. Cependant, comme aucune réponse valide n’est retournée, iOS interprète à tort le blocage comme une défaillance de résolution réseau sur le Wi-Fi. _Connectivity Assist_ intervient alors et répète automatiquement exactement la même requête DNS sur le réseau cellulaire. En mode _Split-Tunnel_, ce traitement de secours cellulaire contourne complètement le tunnel VPN local d'AdGuard. En conséquence, le domaine de publicité est résolu sans filtrage via les données mobiles, et les pubs passent au travers.

## Comment résoudre ce problème

1. Ouvrez l’application _Paramètres_ iOS.
2. Appuyez sur _Wi-Fi_ et assurez-vous que le Wi-Fi est activé.
3. Faites défiler vers le bas jusqu’à _Connectivity Assist_ et désactivez-le. Si cette option n’est pas visible, assurez-vous que _Données mobiles_ (ou _Cellulaire_) est activé dans _Paramètres_ pour que l’option s’affiche.
4. Vérifiez le résultat : ouvrez les applications ou sites web où les publicités apparaissaient auparavant pour confirmer qu’elles ne se chargent plus.

:::note

N’utilisez pas l’écran _Activité_ pour vérifier la correction. AdGuard enregistre les requêtes DNS bloquées sur l’interface Wi-Fi, que iOS contourne ensuite le tunnel via le cellulaire. En conséquence, le journal _Activité_ affichera les demandes bloquées même lorsque les publicités se chargent activement sur votre appareil.

:::

Si les publicités continuent de passer après avoir désactivé _Connectivity Assist_, contactez-nous à [support@adguard.com](mailto:support@adguard.com) pour que nous puissions diagnostiquer votre installation.

## Les alternatives et leurs limites

Si vous préférez ne pas désactiver _Connectivity Assist_, deux autres configurations sont parfois utilisées. Ce sont des solutions de contournement comportant des compromis, pas un correctif, et aucune ne constitue un remplacement de valeur équivalente à sa désactivation.

### Implémentation native

Avec l'_implémentation DNS_ définie sur _Natif_, le serveur DNS est configuré directement par iOS plutôt que par AdGuard. Dans ce mode, AdGuard n’établit pas de tunnel VPN local, ce qui peut réduire la possibilité que les requêtes DNS soient détournées par le système.

Cependant, vous perdez les fonctionnalités essentielles de la Protection DNS d’AdGuard :

- Aucun filtrage DNS local
- Aucune règle DNS personnalisée
- Aucune statistique sur les requêtes DNS dans AdGuard

De plus, l’implémentation _Native_ ne fonctionne pas tant qu’un VPN est actif.

### Full tunnel

En mode _Full-Tunnel_, tout le trafic DNS est routé via AdGuard plutôt que de faire l'objet d'un filtrage sélectif. Bien que cela puisse empêcher la circulation de contourner le tunnel, cela comporte d’importantes réserves :

- Le mode _Full Tunnel_ ne peut pas fonctionner aux côtés d’autres applications VPN — aucun autre VPN personnel ne peut fonctionner en même temps.
- Il peut entraîner des problèmes de connexion : si le serveur DNS choisi ne répond pas, l’accès à Internet cessera complètement de fonctionner.
- It can negatively affect certain apps and services, such as FaceTime.
