---
title: El almacén
description: Dónde llegan sus archivos, cómo se guardan los envíos y cómo encontrarlos.
order: 8
---

El **almacén** son dos cosas:

- en su disco, su **carpeta de descargas**, donde se entrega cada paquete;
- en la interfaz, la pantalla **Almacén**: el **registro** de los envíos que han llegado y el **estado** de su disco.

El muelle guarda lo que se mueve, el almacén lo que ha llegado.

## Adónde van los archivos

Cada envío se entrega en la carpeta elegida en el nuevo envío (`series/doc`, por ejemplo), o en la raíz. Un enlace de carpeta reconstruye su propio árbol.

Un archivo que se está descargando lleva la extensión `.fret`, y toma su nombre real al entregarse. Un archivo que ya existe **nunca se sobrescribe**: el paquete se marca **Ya en el almacén** en su lugar.

## Pasillos

Un **pasillo** es una carpeta con nombre del almacén, como **Películas** para `vídeo/películas`. Cree los suyos en **Ajustes › Pasillos**, con una o varias reglas:

- **Extensiones**: el final del nombre del archivo, como `mkv, mp4`;
- **Transportistas**: de dónde viene el paquete;
- **Palabras del nombre**: un texto presente en el nombre del archivo o del envío.

Cuando sale su primer paquete, un envío sin carpeta va al **primer** pasillo con una regla que coincida. Basta una regla, y todo el envío se queda junto. Si ninguna coincide, va a la raíz. Una carpeta o un pasillo elegidos en el nuevo envío siempre tienen prioridad, y nada de lo ya entregado se mueve.

## Guardar los envíos

Un envío se **guarda**, deja el muelle por el registro, cuando **todos** sus paquetes se han entregado:

- solo, tras el plazo elegido en **Ajustes › Guardar los envíos entregados**: 1 día por defecto, de 1 hora a 7 días, o **Nunca**;
- al instante, con **Guardar 2 envíos entregados** en el muelle, o **Guardar en el almacén** en la página de uno de sus paquetes.

Un envío con una devolución al remitente o un paquete dañado se queda en el muelle, para que usted lo vea. Guardar no cambia nada en el disco: el envío solo cambia de pantalla.

## El registro

Los envíos guardados se listan del más reciente al más antiguo.

- **Buscar en el registro**: una palabra del nombre de un envío, de un paquete o de un enlace, o un número de paquete como `FR-0042`.
- **Todos los transportistas**: mostrar solo los envíos de un transportista.

Haga clic en un envío: aparece su etiqueta, con sus paquetes y su carpeta. Puede entonces:

| Acción | Efecto |
| --- | --- |
| **Desempaquetar de nuevo** | Vuelve a lanzar el desempaquetado de sus archivos comprimidos, con una contraseña si hace falta. |
| **Quitar del registro** | El envío sale del registro; los archivos se quedan en el disco. |
| **Eliminar los archivos** | Borra también sus archivos del disco. Fret pide confirmación. |

### Limpiar el registro

El registro lo conserva todo, salvo que usted elija un plazo en **Ajustes › Almacén › Olvidar los envíos guardados**: 30 días, 90 días o 1 año. Los envíos más antiguos dejan entonces el registro solos. Un envío con un paquete dañado, un paquete que vuelve a transportarse o un desempaque fallido se queda. **Sus archivos nunca se eliminan**, pero Fret ya no reconoce los enlaces de un envío olvidado.

## El estado del disco

A la derecha de la pantalla, **Tu disco** muestra el espacio usado y el espacio libre, y las carpetas más pesadas del almacén.

## Las estadísticas

En la parte superior de la pantalla, **Estadísticas** muestra los paquetes entregados en los últimos 30 días, en el último año o desde el principio, con su reparto **Por transportista** y **Por transitario**. Las cifras se quedan cuando un envío deja el registro, y nunca salen de su máquina.

<div class="more"><b>Para ir más lejos</b><p>La documentación técnica (en inglés), para los detalles y los ajustes avanzados: <a href="https://opalehq.github.io/fret/use/warehouse/">El almacén</a></p></div>
