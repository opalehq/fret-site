---
title: Torrents y usenet
description: Magnets, archivos .torrent y .nzb, confiados al cliente que ya utiliza.
order: 6
---

Fret no es ni un cliente de torrents ni un cliente de usenet: **dirige el que usted ya utiliza**. Añada un magnet, un `.torrent` o un `.nzb` junto a sus enlaces; el cliente lo descarga, Fret lo sigue en el muelle y luego lo guarda en el almacén.

| Cliente | Versión | Lo que transporta |
| --- | --- | --- |
| **qBittorrent** | 5.0 o posterior | Magnets y archivos `.torrent` |
| **Transmission** | 4.0.1 o posterior | Magnets y archivos `.torrent` |
| **SABnzbd** | 4.0 o posterior | Archivos `.nzb` |
| **NZBGet** | 24.3 o posterior | Archivos `.nzb` |

Sin cliente de torrents, AllDebrid o Real-Debrid puede encargarse de sus torrents: vea el final de esta página.

## Conectar su cliente

En la pantalla **Transportistas**, bajo **Clientes**, elija su programa, introduzca su **Dirección** (por ejemplo `http://192.168.1.10:8080`) y sus credenciales, y haga clic en **Conectar**. Pasa a **Conectado** cuando todo está bien.

- **qBittorrent**: active su interfaz web e introduzca su usuario y su contraseña.
- **Transmission**: active su acceso remoto e introduzca su dirección IP en lugar de un nombre.
- **SABnzbd**: su clave de API está en sus ajustes, en «General».
- **NZBGet**: su usuario y su contraseña están en sus ajustes, en «Security». Mantenga activado su historial: Fret encuentra ahí las descargas terminadas.

## Dejar que Fret vea los archivos

Para guardar una descarga, Fret debe **ver la carpeta del cliente**. Si no tiene la misma ruta para los dos, añádala en **Correspondencia de carpetas**.

> **Conviene saber** Con Docker, dé a Fret y al cliente una carpeta común, que contenga también el almacén. Si no, Fret tiene que copiar los archivos, y un torrent compartido ocupa el doble. La [documentación](https://opalehq.github.io/fret/use/torrents-usenet/) da un ejemplo para copiar.

## Añadir una descarga

En **Nuevo envío**, pegue magnets entre sus enlaces, o haga clic en **Añadir un .torrent o un .nzb**. También puede soltar los archivos en la página. Un mismo envío puede mezclarlo todo.

Estos paquetes no ocupan **ninguna puerta del muelle**, y el gálibo no los frena: el cliente tiene sus propios límites.

Para elegir lo que sale, active **Elegir los archivos antes de la salida**. El torrent espera en el muelle: abra su paquete, elija sus archivos y envíelo.

La página del paquete muestra también los **Archivos**, los **Trackers** y los **Pares** del torrent. **Retener en el muelle** y **Liberar** lo ponen en pausa y lo reanudan en el cliente.

## Lo que llega al almacén

| | Un torrent | Un `.nzb` |
| --- | --- | --- |
| Cuándo | Sus archivos están completos | El cliente lo ha reparado y desempaquetado |
| En el almacén | Los mismos archivos, sin ocupar el doble si las dos carpetas están en el mismo disco | Los archivos, movidos |
| En el cliente | El torrent se sigue compartiendo | Los archivos ya no están |

**Eliminar los archivos**, en el almacén, no detiene la compartición. Si el cliente descarga directamente en el almacén, solo hay un ejemplar: Fret le pregunta antes de eliminarlo junto con el torrent.

## Lo que su cliente ya contiene

**Ver sus descargas** muestra todo lo que contiene el cliente, incluso lo que se añadió sin Fret. **Tomar a cargo** convierte una descarga en un envío, seguido y guardado como los demás.

## Los torrents por un transitario

AllDebrid y Real-Debrid también descargan torrents, por su lado: cada archivo se convierte después en un paquete, transportado como un enlace. No se comparte nada desde su conexión.

**Torrents confiados a**, en el nuevo envío, elige entre su transitario y su cliente. La opción por defecto está en **Ajustes › Puertas del muelle**.

> **Conviene saber** Esta ruta se ha probado con una simulación de los dos servicios, no con cuentas reales. Si algo falla con la suya, [díganoslo](https://github.com/opalehq/fret/issues).

<div class="more"><b>Para ir más lejos</b><p>La documentación técnica (en inglés), para los detalles y los ajustes avanzados: <a href="https://opalehq.github.io/fret/use/torrents-usenet/">Torrents y usenet</a></p></div>
