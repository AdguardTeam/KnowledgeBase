---
title: Cómo solucionar el bloqueo de anuncios en apps en iOS 27
sidebar_position: 6
---

:::info

Este artículo trata sobre AdGuard para iOS, un bloqueador de anuncios multifuncional que protege tu dispositivo a nivel del sistema. Para ver cómo funciona de primera mano, [descarga la app AdGuard](https://agrd.io/download-kb-adblock).

:::

Incluso con la [protección de DNS](/adguard-for-ios/features/dns-protection/) activada, a veces puedes encontrarte con anuncios en apps y navegadores distintos de Safari. En dispositivos con iOS 27 o posterior que usan la implementación de DNS de _AdGuard_ en modo _Split-Tunnel_, la función del sistema _Connectivity Assist_ puede interferir con la protección de DNS.

Como es un problema conocido, AdGuard muestra de forma proactiva un aviso único — **Connectivity Assist puede afectar al bloqueo de anuncios** — cuando se cumplen todas las condiciones siguientes:

- El dispositivo ejecuta iOS 27 o posterior
- La _protección de DNS_ está activada
- La _implementación de DNS_ está configurada como _AdGuard_
- El _modo de túnel_ está configurado como _Split_
- El aviso no se ha mostrado ni descartado antes

![Aviso de Connectivity Assist](https://cdn.adtidy.org/content/kb/ad_blocker/iOS/connectivity-assist-warning-new.png)

Este aviso puede aparecer en la pantalla principal, en la pantalla _Protección_ o en la pantalla _Protección de DNS_. Solo indica un posible conflicto: iOS restringe que las apps de terceros lean las opciones del sistema, así que AdGuard no puede detectar si _Connectivity Assist_ está realmente activado. Si ya has descartado el aviso, no volverá a aparecer.

:::note

El bloqueo de anuncios en Safari puede seguir funcionando con normalidad aunque aparezcan anuncios en otras apps. Safari usa reglas de bloqueo de contenido directamente dentro del navegador, que funcionan con independencia de la protección de DNS y no se ven afectadas por el enrutamiento de red.

:::

## Qué es Connectivity Assist y por qué importa

En iOS 27, Apple cambió el nombre de _Wi-Fi Assist_ a _Connectivity Assist_ y lo trasladó a _Ajustes_ → _Wi-Fi_. Cuando está activada, permite que tu dispositivo use datos móviles para complementar el Wi-Fi siempre que la conexión inalámbrica sea lenta o inestable.

Este mecanismo entra en conflicto directo con la protección de DNS. Cuando una app solicita un dominio de anuncios por Wi-Fi, la consulta llega al túnel local de AdGuard y se bloquea como se espera. Sin embargo, como no se devuelve ninguna respuesta válida, iOS interpreta el bloqueo como un fallo de resolución de red en el Wi-Fi. _Connectivity Assist_ interviene entonces y repite automáticamente la misma consulta DNS por la red móvil. En el modo _Split-Tunnel_, este fallback móvil omite por completo el túnel VPN local de AdGuard. Como resultado, el dominio de anuncios se resuelve sin filtrar por los datos móviles y los anuncios se cuelan.

## Cómo solucionar este problema

1. Abre la app _Ajustes_ de iOS.
2. Toca _Wi-Fi_ y asegúrate de que el Wi-Fi esté activado.
3. Desplázate hasta _Connectivity Assist_ y desactívalo. Si esta opción no aparece, asegúrate de que _Datos móviles_ (o _Celular_) esté activado en _Ajustes_ para que aparezca el interruptor.
4. Verifica el resultado: abre las apps o sitios web donde antes aparecían anuncios para confirmar que ya no se cargan.

:::note

No uses la pantalla _Actividad_ para verificar la solución. AdGuard registra las consultas DNS bloqueadas en la interfaz Wi-Fi independientemente de que iOS posteriormente eluda el túnel por la red móvil. Como resultado, el registro de _Actividad_ mostrará solicitudes bloqueadas incluso cuando se estén cargando anuncios activamente en tu dispositivo.

:::

Si los anuncios siguen colándose después de desactivar _Connectivity Assist_, escríbenos a [support@adguard.com](mailto:support@adguard.com) para que podamos diagnosticar tu configuración.

## Alternativas y sus limitaciones

Si prefieres no desactivar _Connectivity Assist_, a veces se usan otras dos configuraciones. Son soluciones alternativas con contrapartidas, no una solución definitiva, y ninguna equivale a desactivarlo.

### Implementación nativa

Con la _implementación de DNS_ configurada como _Nativa_, el servidor DNS lo configura iOS directamente, no AdGuard. En este modo, AdGuard no establece un túnel VPN local, lo que puede reducir la posibilidad de que el sistema desvíe las consultas DNS.

Sin embargo, pierdes funciones esenciales de la protección de DNS de AdGuard:

- Sin filtrado DNS local
- Sin reglas DNS personalizadas
- Sin estadísticas de consultas DNS en AdGuard

Además, la implementación _Nativa_ no funciona mientras hay una VPN activa.

### Túnel completo

En el modo _Full-Tunnel_, todo el tráfico DNS se enruta a través de AdGuard en lugar de filtrarse de forma selectiva. Aunque esto puede impedir que el tráfico eluda el túnel, conlleva advertencias importantes:

- El modo de túnel _completo_ no puede ejecutarse junto con otras apps de VPN — ninguna otra VPN personal puede ejecutarse al mismo tiempo.
- Puede causar problemas de conexión: si el servidor DNS elegido no responde, el acceso a Internet dejará de funcionar por completo.
- Puede afectar negativamente a ciertas apps y servicios, como FaceTime.
