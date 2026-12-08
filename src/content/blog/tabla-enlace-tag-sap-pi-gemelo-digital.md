---
title: "Tabla de enlace TAG, SAP y PI: la base de un gemelo digital"
description: Qué es la tabla que une cada TAG del modelo 3D con su equipo SAP y su punto de PI, qué columnas lleva y qué debe preparar tu área de mantención.
date: 2026-12-08T12:00:00-03:00
category: Guía
capsule: Un gemelo digital de planta muestra datos de mantenimiento y de operación junto al modelo 3D gracias a una tabla de enlace. Esa tabla une cada TAG de planta con su registro en SAP, sus puntos de PI y, cuando hay despiece, las piezas del manual. El modelo 3D lo construye quien escanea, pero la tabla depende de los datos maestros de tu faena y se valida con mantenimiento. Si la tabla tiene errores, el visor muestra datos de otro equipo aunque la geometría esté perfecta.
faq:
  - q: ¿Qué es la tabla de enlace de un gemelo digital?
    a: Es la lista que dice, para cada objeto del modelo 3D, cuál es su TAG de planta, su registro en SAP, los puntos de PI que le corresponden y las piezas de su manual. Con ella el visor sabe qué aviso, qué orden y qué tendencia mostrar cuando seleccionas una bomba o un instrumento. En el caso de demostración de 3D Ultra esa tabla se valida con mantenimiento antes de conectar los sistemas.
  - q: ¿Qué diferencia hay entre ubicación técnica y equipo en SAP?
    a: Según la documentación de SAP, la ubicación técnica es el lugar donde se hace un trabajo de mantenimiento y se ordena en una jerarquía, y el equipo es el objeto físico que se instala en ese lugar. Un equipo puede pasar por varias ubicaciones en su vida útil, o quedar en bodega, y SAP registra cada periodo en su historial de uso.
  - q: ¿Qué es un tag de PI?
    a: AVEVA lo define como el nombre asignado a un punto de PI, guardado en su atributo tag. Ese nombre identifica el punto de forma única en el archivo de datos y es el que usan las herramientas cliente para leer o escribir valores. Por eso el visor lee cada señal con el tag de PI que la tabla le asigna a cada TAG de planta.
  - q: ¿Qué tiene que entregar mi faena para pasar de datos de ejemplo a datos reales?
    a: La lista de TAG con su equipo SAP, los puntos de PI con sus límites de alarma, los manuales de partes o las listas de materiales de los equipos críticos y un acceso de solo lectura a SAP y a PI. Es lo que pide el caso de demostración de 3D Ultra para reemplazar sus datos de ejemplo.
  - q: ¿El visor puede modificar algo en SAP o en PI?
    a: En el esquema del caso de demostración, no. La conexión con SAP y PI es de solo lectura y pasa por un intermediario, con las credenciales fuera de la página web. El visor muestra avisos, órdenes, stock y tendencias, y las órdenes se siguen creando y cerrando en SAP como siempre.
related:
  - anchor: "Caso de demostración: gemelo digital de una bomba con despiece, SAP y PI"
    url: /casos/gemelo-digital-bomba-despiece-sap-pi
  - anchor: "Caso: gemelo digital área RAF, Fundición Potrerillos"
    url: /casos/gemelo-digital-raf-potrerillos
  - anchor: "Guía: gemelos digitales en fundiciones de cobre"
    url: /guias/gemelos-digitales-fundiciones-cobre
  - anchor: Biblioteca de equipos mineros en 3D
    url: /biblioteca/
sister:
  site: as-built.cl
  anchor: "Del modelo 3D al gemelo digital: qué falta conectar"
  url: https://as-built.cl/blog/que-es-gemelo-digital-mineria
sources:
  - title: "Gemelo digital de una bomba: del escáner láser al despiece con SAP y PI, caso de demostración de 3D Ultra"
    url: https://3d-ultra.cl/casos/gemelo-digital-bomba-despiece-sap-pi
  - title: "Gemelo digital del área RAF, Fundición Potrerillos, 3D Ultra"
    url: https://3d-ultra.cl/casos/gemelo-digital-raf-potrerillos
  - title: "Functional location, documentación de SAP"
    url: https://help.sap.com/doc/237bbb53707db44ce10000000a174cb4/3.6/en-US/bed5b853dcfcb44ce10000000a174cb4.html
  - title: "Equipment at Functional Locations, documentación de SAP"
    url: https://help.sap.com/saphelp_46c/helpdata/en/01/d546244ab311d189740000e8322d00/content.htm
  - title: "PI tag, glosario de documentación de AVEVA"
    url: https://docs.aveva.com/bundle/glossary/page/PI_tag.html.html
  - title: "How Digital Twins in SAP Environments Drive Smarter Operations and Faster Decisions, LeverX, diciembre de 2026"
    url: https://leverx.com/en-us/blog/digital-twins-in-sap
  - title: "«La IA permite adelantarse a las fallas»: minería acelera uso de gemelos digitales, Reporte Minero, mayo de 2026"
    url: https://www.reporteminero.cl/noticia/entrevistas/2026/05/ia-gemelos-digitales-mineria-mapla-mantemin-2026
tags: [gemelo digital, SAP PM, PI, TAG de planta, datos maestros, mantención]
generated_by: claude
---

Cuando alguien muestra un gemelo digital de planta, lo primero que se mira es el modelo 3D. Lo que hace que sirva para mantención está en otro lado, en una tabla bastante menos vistosa que dice qué equipo SAP y qué señales de PI le corresponden a cada objeto del modelo. Si esa tabla está mal, seleccionas la bomba de la línea 1 y el visor te muestra la vibración de la línea 2.

El tema volvió a la conversación este año. En MAPLA-MANTEMIN 2026, según Reporte Minero, los gemelos digitales aparecieron ligados a la gestión de activos y al mantenimiento predictivo en procesos del cobre. Un artículo de LeverX publicado el 4 de diciembre de 2026 recuerda que SAP no vende el gemelo digital como un producto único y que se arma combinando sus soluciones con las fuentes de datos de operación. La pieza que hace esa combinación posible, en una planta concreta, es la tabla de enlace.

## Tres nombres para la misma bomba

Una bomba de proceso suele tener por lo menos tres identidades.

La primera es el TAG de planta, el que aparece en los diagramas, en la placa de terreno y, si el modelo se hizo bien, en el objeto 3D. En el [caso de demostración de la bomba](/casos/gemelo-digital-bomba-despiece-sap-pi) cada equipo, tubería e instrumento del modelo lleva su TAG.

La segunda vive en SAP y casi siempre son dos registros. La documentación de SAP define la ubicación técnica como el lugar donde se hace un trabajo de mantenimiento, ordenado en una jerarquía según criterios funcionales, de proceso o de espacio. El equipo es el objeto físico que se instala en esa ubicación. Un equipo puede pasar por distintas ubicaciones durante su vida útil o quedar en bodega, y SAP anota cada periodo en el historial de uso del equipo.

La tercera está en PI. AVEVA define el tag de PI como el nombre de un punto, que lo identifica de forma única en el archivo de datos y que usan las herramientas para leer sus valores. Una sola bomba puede tener varios puntos, como presión, caudal, corriente del motor o vibración de cada rodamiento.

## Una fila de la tabla

La tabla de enlace pone esas identidades en la misma fila. En la muestra de 3D Ultra cada fila une el TAG, el equipo SAP, el punto de PI y la pieza del manual de partes. Con eso funciona el evento de ejemplo de la demostración. Sube la vibración del rodamiento del lado acoplamiento y cruza la alarma en PI, el modelo destaca la pieza 321, que es ese rodamiento, y en SAP aparecen el aviso y la orden para cambiarlo, junto al stock del repuesto en bodega.

Ninguno de esos saltos lo hace el modelo 3D por sí solo. Cada uno sale de una fila bien llenada.

## La decisión que conviene tomar temprano

Como en SAP el lugar y el objeto son registros distintos, hay que decidir a cuál apunta cada objeto del modelo. Si apuntas al equipo, el día que cambian la bomba por una reparada el modelo queda enlazado al equipo que ya salió a taller. Si apuntas a la ubicación técnica, el visor puede preguntar qué equipo está instalado ahí en ese momento.

Ninguna respuesta sirve para todos los casos. Un instrumento fijo y un motor que rota entre bodega y terreno se comportan distinto. Lo importante es que la regla quede escrita y la acuerden mantención y quien construye el visor antes de llenar la tabla.

## Lo que suele aparecer al cruzar las listas

Al juntar la lista de TAG con los registros de SAP y los puntos de PI aparecen diferencias que nadie veía mientras cada sistema vivía por su cuenta. Hay TAG del diagrama que no tienen equipo en SAP, puntos de PI con nombres heredados de un sistema de control anterior o señales que nadie sabe a qué equipo pertenecen. Encontrarlas antes de conectar el visor es parte del trabajo. Por eso, en la demostración, la tabla se revisa con mantenimiento además de armarse desde las exportaciones de cada sistema.

## Qué preparar en tu área

Para pasar de los datos de ejemplo a los de tu planta, el caso de demostración pide cuatro cosas:

- La lista de TAG con su equipo SAP.
- Los puntos de PI con sus límites de alarma.
- Los manuales de partes o las listas de materiales de los equipos críticos.
- Un acceso de solo lectura a SAP y a PI.

La conexión pasa por un intermediario, con las credenciales fuera de la página. El visor solo lee. Avisos y órdenes se siguen creando en SAP como siempre.

Conviene partir por un área acotada. La demostración usa una sola sala de bombas de agua de proceso. En el [gemelo digital del área RAF de la Fundición Potrerillos](/casos/gemelo-digital-raf-potrerillos), de CODELCO División Salvador, el modelo navegable se integró con datos de procesos operacionales para planificar mantenimientos mayores. Empezar por un área deja probar la regla de enlace y la validación con tu gente antes de extenderla al resto de la planta.

Si quieres ver cómo se comporta la tabla en la práctica, abre la [muestra interactiva](/casos/gemelo-digital-bomba-despiece-sap-pi), selecciona la bomba y lanza el evento de ejemplo. Para el contexto de fundición, la [guía de gemelos digitales en fundiciones de cobre](/guias/gemelos-digitales-fundiciones-cobre) explica qué más entra en un proyecto completo.
