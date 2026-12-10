---
title: Problèmes de compatibilités connus avec les applications Android
sidebar_position: 14
---

:::info

Cet article concerne AdGuard pour Android, un bloqueur de publicité multifonctionnel qui protège votre appareil au niveau système. Pour voir comment ça fonctionne, [téléchargez l'application AdGuard](https://agrd.io/download-kb-adblock)

:::

## Applications VPN

Si vous utilisez AdGuard en mode de filtrage *VPN local*, vous ne pouvez pas exécuter d'autres applications VPN en même temps. Pour résoudre ce problème, nous vous proposons :

- Utilisez [AdGuard VPN](https://adguard-vpn.com/welcome.html), son *mode intégré* permet à deux applications de fonctionner simultanément
- Configurez votre application VPN pour qu'elle agisse comme un [proxy sortant](../solving-problems/outbound-proxy.md) et mettez en place un proxy sortant local en utilisant les paramètres de l'application tierce
- Passez en mode *proxy automatique*. Lorsque vous faites cela, AdGuard cessera d'utiliser le VPN local et reconfigurera iptables à la place
- Passez en mode *proxy manuel*. Pour ce faire, accédez à *Paramètres* → *Filtrage* → *Réseau* → *Mode de routage*

:::note Compatibilité

Le mode *proxy automatique* n'est accessible que sur les appareils rootés. Pour le *proxy manuel*, l'accès root est nécessaire sur les appareils exécutant Android 10 ou une version ultérieure.

:::

## DNS privé

La fonctionnalité DNS privé a été introduite dans Android Pie. Avant la version Q, le DNS privé ne perturbait pas la logique du filtrage DNS AdGuard et le transfert DNS via AdGuard fonctionnait normalement. Mais à partir de la version Q, la présence du DNS privés oblige les applications à rediriger le trafic via le résolveur du système plutôt que via AdGuard. Consultez le [blog des développeurs](https://android-developers.googleblog.com/2018/04/dns-over-tls-support-in-android-p.html) Android pour plus d'informations.

- Pour résoudre le problème avec le DNS privé, utilisez la règle `$network`

Certains fabricants d'appareils gardent les paramètres DNS privés masqués et définissent le mode 'Automatique' comme mode par défaut. Ainsi, il est impossible de désactiver le DNS privé mais nous pouvons faire croire au système que le serveur en amont n'est pas valide en le bloquant avec une règle `$network`. Par exemple, si le service utilise le DNS Google par défaut, nous pouvons ajouter les règles `|8.8.4.4^$network` et `|8.8.8.8^$network` pour bloquer le DNS Google.

## Navigateurs non pris en charge

### Navigateurs UC : UC Browser, UC Browser for x86, UC Mini, UC Browser HD

Pour pouvoir filtrer le trafic HTTPS, AdGuard exige que l'utilisateur ajoute un certificat à la liste des certificats de confiance de l'appareil. Malheureusement, les navigateurs UC ne font pas confiance aux certificats utilisateur, AdGuard ne peut donc pas y effectuer de filtrage HTTPS.

- Pour résoudre ce problème, déplacez le [certificat vers le dépôt de certificats système](../solving-problems/https-certificate-for-rooted.md)

:::note Compatibilité

Nécessite un accès root.

:::

### Dolphin Browser: Dolphin Browser, Dolphin Browser Express

AdGuard ne peut pas filtrer son trafic lorsqu’il fonctionne en mode *Proxy manuel*, car ce navigateur ignore les paramètres proxy du système.

- Utilisez le mode de filtrage *VPN local* pour résoudre ce problème

### Opera mini : Opera mini, Opera mini avec Yandex

Opera mini achemine le trafic via une compression proxy par défaut et AdGuard ne peut pas le décompresser et le filtrer en même temps.

- Il n'y a pas de solution pour le moment

### Puffin Browser : Puffin Browser, Puffin Browser Pro

Le navigateur Puffin achemine le trafic via une compression proxy par défaut et AdGuard ne peut pas le décompresser et le filtrer en même temps.

- Il n'y a pas de solution pour le moment
