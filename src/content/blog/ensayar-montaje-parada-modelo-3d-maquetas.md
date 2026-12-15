---
title: "Ensayar un montaje antes de la parada: modelo 3D y maquetas"
description: Cómo ensayar un montaje complejo antes de una parada de planta con un modelo 3D de la planta actual, revisión de interferencias y maquetas impresas a escala.
date: 2026-12-15T12:00:00-03:00
category: Guía
capsule: Un montaje complejo dentro de una parada de planta se puede ensayar antes de que empiece, primero en un modelo 3D y después con maquetas impresas. El modelo tiene que partir de la planta como está hoy, levantada con escaneo láser, porque los planos antiguos no muestran las modificaciones acumuladas. Sobre ese modelo se buscan interferencias, también con las piezas en movimiento, y las maquetas a escala sirven para que cada cuadrilla entienda la geometría y practique las uniones críticas. En la rueda de moldeo de ánodos de CODELCO Potrerillos, 3D Ultra usó maquetas a escala 1:50, 1:10 y 1:1.
faq:
  - q: ¿Qué significa ensayar un montaje antes de una parada?
    a: Significa recorrer la secuencia del montaje antes de la ventana de parada, primero en un modelo 3D de la planta actual y después con maquetas físicas cuando hace falta. El modelo sirve para encontrar interferencias y revisar accesos. Las maquetas ayudan a que soldadores, mecánicos y electricistas entiendan la geometría y practiquen las uniones que no admiten error.
  - q: ¿Por qué el modelo tiene que salir de un escaneo láser y no de los planos?
    a: Porque en plantas antiguas los planos suelen ser de la construcción original y no reflejan décadas de cambios. En el área RAF de la Fundición Potrerillos los planos as-built tenían más de 30 años. Si revisas interferencias contra un plano desactualizado, el ensayo te da por buena una maniobra que en terreno choca con una tubería que se agregó después.
  - q: ¿Se pueden revisar interferencias directamente contra la nube de puntos?
    a: Sí. Según la documentación de Autodesk, la herramienta Clash Detective de Navisworks compara geometría 3D con nubes de puntos de escaneo láser. También marca choques de objetos en movimiento si la enlazas a una animación, y choques en el tiempo si la enlazas a la programación del proyecto en TimeLiner. Autodesk indica que esa función está disponible solo en Navisworks Manage.
  - q: ¿Para qué sirve cada escala de maqueta?
    a: En la rueda de moldeo de CODELCO Potrerillos, la maqueta 1:50 mostró la rueda con sus tuberías, accesos y estructuras vecinas y se usó en las reuniones de planificación de la parada. La 1:10 detalló la zona de vertido y los moldes con sus interfaces críticas. La 1:1 replicó los componentes de interfaz para que soldadores y mecánicos ensayaran el ensamblaje.
  - q: ¿Qué tiene que entregar mi área para preparar un ensayo así?
    a: La secuencia de montaje que tienes prevista, los planos o modelos de los componentes nuevos, el acceso para escanear la zona en una ventana coordinada con los turnos y alguien de cada disciplina que revise el modelo. Con eso se arma el modelo de la planta actual, se cruzan las piezas nuevas y se decide qué uniones merecen maqueta.
related:
  - anchor: "Caso: rueda de moldeo de ánodos, Potrerillos"
    url: /casos/rueda-moldeo-anodos-potrerillos
  - anchor: "Caso: gemelo digital área RAF, Fundición Potrerillos"
    url: /casos/gemelo-digital-raf-potrerillos
  - anchor: Cómo se arma un procedimiento de mantención animado en 3D
    url: /blog/procedimiento-mantencion-animado-3d
  - anchor: "Guía: gemelos digitales en fundiciones de cobre"
    url: /guias/gemelos-digitales-fundiciones-cobre
sister:
  site: as-built.cl
  anchor: Revisar interferencias antes de ampliar una planta
  url: https://as-built.cl/blog/interferencias-ampliacion-planta
sources:
  - title: "Adaptación de la rueda de moldeo para ánodos tipo Chuquicamata, Fundición Potrerillos, 3D Ultra"
    url: https://3d-ultra.cl/casos/rueda-moldeo-anodos-potrerillos
  - title: "Gemelo digital del área RAF, Fundición Potrerillos, 3D Ultra"
    url: https://3d-ultra.cl/casos/gemelo-digital-raf-potrerillos
  - title: "Overview of Clash Detective Tool, documentación de Autodesk Navisworks 2025"
    url: https://help.autodesk.com/cloudhelp/2025/ENU/Navisworks-Clash-Detective/files/GUID-36D9904E-12F3-4F82-8DD3-C2103DB0BC29.htm
  - title: "3D printing as an ally of the modern refinery operator, Foro3D, mayo de 2026"
    url: https://foro3d.com/en/2026/mayo/la-impresion-3d-como-aliada-del-operador-de-refineria-moderna.html
  - title: "Why industrial scale models are becoming essential project tools, Future Mining"
    url: https://futuremining.net.au/why-industrial-scale-models-are-becoming-essential-project-tools/
  - title: "La FTC y el diagnóstico de las fundiciones de Codelco, Reporte Minero, 11 de diciembre de 2026"
    url: https://reporteminero.cl/noticia/noticias/2026/12/ftc-cuestiona-fontaine-fundiciones-codelco-modernizacion
tags: [parada de planta, montaje, interferencias, maquetas 3D, impresión 3D, fundición]
generated_by: claude
---

Una parada de planta se planifica durante meses y se ejecuta en pocos días. En esos días entran a la misma zona cuadrillas de mecánica, soldadura, electricidad y control, y cada una trae su parte del montaje. Si algo no calza, el problema aparece cuando la planta ya está detenida y el reloj corre. Por eso conviene ensayar el montaje antes, primero en un modelo 3D y, cuando la geometría lo pide, con maquetas en la mano.

El tema tiene contexto este mes. El 11 de diciembre, Reporte Minero publicó que la Federación de Trabajadores del Cobre atribuye las pérdidas de las fundiciones de Codelco a la operación de las plantas y pide un plan de modernización. Más allá de esa discusión, la parada es uno de los momentos en que la operación de una planta se juega en pocos días.

## Primero, la planta como está hoy

Un ensayo vale lo que vale el modelo sobre el que se hace. En fundiciones con décadas de operación, los planos suelen ser de la construcción original. En el [área RAF de la Fundición Potrerillos](/casos/gemelo-digital-raf-potrerillos), de CODELCO División Salvador, los planos as-built tenían más de 30 años y no mostraban las modificaciones de ingeniería acumuladas.

Si ensayas contra esos planos, el modelo te deja pasar una pieza por donde hoy hay una tubería que nadie dibujó. Por eso el primer paso es levantar la zona con escaneo láser. En el área RAF se hizo con un escáner FARO Focus Core, en sesiones coordinadas con los turnos de la fundición para no interferir con la producción. Con esa nube se arma el modelo de la planta actual, y sobre él se montan las piezas nuevas.

## Interferencias, también con las piezas en movimiento

Con el modelo actual y los componentes nuevos en el mismo sistema de coordenadas, se buscan los choques. Hay software hecho para eso. La documentación de Autodesk describe que Clash Detective, en Navisworks, compara geometría 3D con nubes de puntos de escaneo láser. Si lo enlazas a una animación, marca choques de objetos en movimiento, y si lo enlazas a TimeLiner revisa los choques a lo largo de la programación del proyecto. Autodesk aclara que esa función es solo para Navisworks Manage.

Lo de las piezas en movimiento importa en un montaje. Una pieza puede caber en su posición final y chocar mientras entra, colgada de un tecle o girando para pasar entre dos vigas. En la [rueda de moldeo de ánodos de Potrerillos](/casos/rueda-moldeo-anodos-potrerillos), uno de los entregables fue justamente la simulación del montaje en 3D antes de la parada, para detectar interferencias a tiempo.

## Cuándo pasar a una maqueta

Un modelo en pantalla le sirve a quien está acostumbrado a navegarlo. A un soldador que tiene que hacer una unión en un espacio estrecho le sirve más tener la pieza en la mano. La idea aparece en otras industrias. Un artículo de Foro3D de mayo de 2026 da como ejemplo imprimir a escala un intercambiador de calor para practicar su desarme antes de la parada real. Global3D, una empresa australiana de maquetas industriales, menciona en Future Mining la planificación de paradas, la identificación de peligros y la capacitación entre los usos de sus modelos en proyectos de petróleo y gas.

En la rueda de moldeo, CODELCO necesitaba adaptar el equipo para producir ánodos en formato Chuquicamata. Eso implicaba modificar moldes, enfriamiento y el mecanismo de desmolde, con mecánica, hidráulica, electricidad y control trabajando a la vez. Fabricamos maquetas en tres escalas, cada una para una pregunta distinta:

- A escala 1:50, la rueda completa con sus tuberías, accesos y estructuras vecinas, para las reuniones de planificación de la parada.
- A escala 1:10, la zona de vertido y los moldes, con las interfaces dimensionales críticas identificadas.
- A escala 1:1, réplicas de los componentes de interfaz para que soldadores y mecánicos practicaran el ensamblaje antes de entrar a terreno.

La maqueta 1:50 ordena la conversación entre jefaturas. La 1:1 es para las manos de quien va a apretar el perno o hacer el cordón. No todas las uniones la necesitan, y elegir cuáles sí es parte del ensayo.

## Qué preparar en tu área

Para ensayar un montaje así conviene reunir:

- La secuencia de montaje prevista, con las maniobras de izaje.
- Los planos o modelos de los componentes nuevos.
- Una ventana para escanear la zona, coordinada con operaciones.
- Una persona de cada disciplina que revise el modelo y las interferencias.

Con eso se arma el modelo de la planta actual, se cruzan las piezas nuevas y se decide qué uniones merecen maqueta. Si además quieres que la cuadrilla repase la secuencia en video, el mismo modelo sirve para un [procedimiento animado en 3D](/blog/procedimiento-mantencion-animado-3d).

Lo más útil es empezar por el montaje que más te preocupa de la próxima parada, ese que todos saben que es estrecho o que nunca se ha hecho con la configuración nueva. Para ver cómo encaja este trabajo en un proyecto más grande, revisa la [guía de gemelos digitales en fundiciones de cobre](/guias/gemelos-digitales-fundiciones-cobre).
