---
title: Como corrigir o bloqueio de anúncios em apps no iOS 27
sidebar_position: 6
---

:::info

Este artigo é sobre o AdGuard para iOS, um bloqueador de anúncios multifuncional que protege seu dispositivo no nível do sistema. Para ver como funciona na prática, [baixe o app AdGuard](https://agrd.io/download-kb-adblock).

:::

Mesmo com a [proteção de DNS](/adguard-for-ios/features/dns-protection/) ativada, você ainda pode encontrar anúncios em apps e navegadores além do Safari. Em dispositivos com iOS 27 ou posterior usando a implementação de DNS _AdGuard_ no modo _Split-Tunnel_, o recurso do sistema _Connectivity Assist_ pode interferir na proteção de DNS.

Como é um problema conhecido, o AdGuard exibe proativamente um aviso único — **O Connectivity Assist pode afetar o bloqueio de anúncios** — quando todas as condições a seguir forem atendidas:

- O dispositivo executa o iOS 27 ou posterior
- A _proteção de DNS_ está ativada
- A _implementação de DNS_ está definida como _AdGuard_
- O _modo de túnel_ está definido como _Split_
- O aviso ainda não foi exibido nem dispensado

![Aviso do Connectivity Assist](https://cdn.adtidy.org/content/kb/ad_blocker/iOS/connectivity-assist-warning-new.png)

Este alerta pode aparecer na tela principal, na tela _Proteção_ ou na tela _Proteção de DNS_. Ele indica apenas um possível conflito: o iOS restringe que apps de terceiros leiam as opções do sistema, então o AdGuard não consegue detectar se o _Connectivity Assist_ está realmente ativado. Se você já dispensou o aviso, ele não aparecerá novamente.

:::note

O bloqueio de anúncios no Safari pode continuar funcionando normalmente mesmo quando anúncios aparecem em outros apps. O Safari usa regras de bloqueio de conteúdo diretamente dentro do navegador, que funcionam independentemente da proteção de DNS e não são afetadas pelo roteamento de rede.

:::

## O que é o Connectivity Assist e por que ele importa

No iOS 27, a Apple renomeou o _Wi-Fi Assist_ para _Connectivity Assist_ e o moveu para _Ajustes_ → _Wi-Fi_. Quando ativado, ele permite que seu dispositivo use dados móveis para complementar o Wi-Fi sempre que a conexão sem fio estiver lenta ou instável.

Esse mecanismo conflita diretamente com a proteção de DNS. Quando um app solicita um domínio de anúncios pelo Wi-Fi, a consulta chega ao túnel local do AdGuard e é bloqueada como esperado. No entanto, como nenhuma resposta válida é retornada, o iOS interpreta o bloqueio como uma falha de resolução de rede no Wi-Fi. O _Connectivity Assist_ então intervém e repete automaticamente a mesma consulta DNS pela rede celular. No modo _Split-Tunnel_, esse fallback celular contorna completamente o túnel VPN local do AdGuard. Como resultado, o domínio de anúncios é resolvido sem filtragem pelos dados móveis, e os anúncios passam.

## Como corrigir este problema

1. Abra o app _Ajustes_ do iOS.
2. Toque em _Wi-Fi_ e certifique-se de que o Wi-Fi está ativado.
3. Role a tela até _Connectivity Assist_ e desative-o. Se esta opção não estiver visível, certifique-se de que _Dados móveis_ (ou _Celular_) está ativado em _Ajustes_ para que a opção apareça.
4. Verifique o resultado: abra os apps ou sites onde anúncios apareciam antes para confirmar que eles não carregam mais.

:::note

Não use a tela _Atividade_ para verificar a correção. O AdGuard registra as consultas DNS bloqueadas na interface Wi-Fi independentemente de o iOS posteriormente contornar o túnel pela rede celular. Como resultado, o registro de _Atividade_ mostrará solicitações bloqueadas mesmo quando anúncios estiverem carregando ativamente no seu dispositivo.

:::

Se os anúncios ainda passarem depois de desativar o _Connectivity Assist_, entre em contato conosco em [support@adguard.com](mailto:support@adguard.com) para que possamos diagnosticar sua configuração.

## Alternativas e suas limitações

Se você preferir não desativar o _Connectivity Assist_, às vezes são usadas duas outras configurações. São soluções alternativas com trade-offs, não uma correção, e nenhuma delas equivale a desativá-lo.

### Implementação nativa

Com a _implementação de DNS_ definida como _Nativa_, o servidor DNS é configurado diretamente pelo iOS, e não pelo AdGuard. Neste modo, o AdGuard não estabelece um túnel VPN local, o que pode reduzir a possibilidade de as consultas DNS serem desviadas pelo sistema.

No entanto, você perde recursos essenciais da proteção de DNS do AdGuard:

- Sem filtragem DNS local
- Sem regras DNS personalizadas
- Sem estatísticas de consultas DNS no AdGuard

Além disso, a implementação _Nativa_ não funciona enquanto uma VPN está ativa.

### Túnel completo

No modo _Full-Tunnel_, todo o tráfego DNS é roteado pelo AdGuard em vez de ser filtrado seletivamente. Embora isso possa impedir que o tráfego contorne o túnel, traz ressalvas significativas:

- O modo de túnel _completo_ não pode funcionar junto com outros apps de VPN — nenhuma outra VPN pessoal pode ser executada ao mesmo tempo.
- Pode causar problemas de conexão: se o servidor DNS escolhido não responder, o acesso à Internet deixará de funcionar por completo.
- Pode afetar negativamente alguns apps e serviços, como o FaceTime.
