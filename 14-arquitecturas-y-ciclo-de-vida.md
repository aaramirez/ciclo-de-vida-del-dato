---
titulo: "Almacén, lakehouse y malla de datos: cómo cambian el ciclo de vida"
curso: "Ciclo de vida y gobierno del dato: de la captura a la eliminación"
posicion: "Capítulo 14 de 16"
url: https://aaramirez.github.io/ciclo-de-vida-del-dato/14-arquitecturas-y-ciclo-de-vida.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Almacén, lakehouse y malla de datos: cómo cambian el ciclo de vida

*Ricardo Sandoval propone mover los datos de ventas de Alimentos Ejemplo a un lago nuevo, más barato y flexible, y alguien más habla de una «malla de datos». Gabriela Ferreyra hace una sola pregunta: cuando eso esté funcionando, ¿quién responderá por la calidad, el catálogo y la retención de «ventas diarias»? Este capítulo no enseña a construir ninguna plataforma (eso es de «Ingeniería de datos»): enseña qué cambia en el gobierno cuando los datos viven en un almacén, un lago, un lakehouse o una malla, qué es un producto de datos y cómo se borra de verdad en una plataforma que guarda versiones. Harás dos laboratorios y dos prácticas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ciclo-de-vida-del-dato/14-arquitecturas-y-ciclo-de-vida.html.

**Gabriela Ferreyra**, jefa de datos y gobierno del dato de **Alimentos Ejemplo** (empresa ficticia, con datos sintéticos), escucha dos propuestas el mismo lunes. **Ricardo Sandoval**, jefe de tecnología, quiere llevar los datos de ventas a un lago nuevo: guarda de todo y cuesta menos. Y alguien del comité menciona una «malla de datos» que vio en una conferencia. Gabriela no discute la tecnología: ya hay un almacén de datos, con la carga nocturna de las 02:00, que alimenta el tablero «Ventas · noviembre 2026». Lo que pregunta es otra cosa: **si cambiamos de arquitectura, ¿quién responde por la calidad, por el catálogo y por la retención de «ventas diarias»?** La respuesta del capítulo es que la arquitectura cambia dónde viven los datos, pero no quién responde por ellos.

**Lo que no se repite aquí.** Cómo se construye un almacén, un lago, un lakehouse o una malla, con sus tablas, sus capas y sus herramientas, está en el curso [«Ingeniería de datos»](https://aaramirez.github.io/ingenieria-de-datos/): [el almacén](https://aaramirez.github.io/ingenieria-de-datos/05-data-warehouse.html), [el lago y el lakehouse](https://aaramirez.github.io/ingenieria-de-datos/06-data-lake-y-lakehouse.html) y [los patrones de plataformas](https://aaramirez.github.io/ingenieria-de-datos/13-patrones-de-plataformas.html). Aquí se mira lo que a una empresa le toca **gobernar**.

Repaso en una línea: [el capítulo 4](https://aaramirez.github.io/ciclo-de-vida-del-dato/04-usar-y-transformar.html) presentó los **contratos de datos** y el [capítulo 12](https://aaramirez.github.io/ciclo-de-vida-del-dato/12-metadatos-catalogo-linaje.html) el catálogo y el linaje de «clientes activos», que pasa por `dw.dim_cliente`, `dw.fact_ventas` y la vista `dw.v_clientes_activos`. Este capítulo los usa.

## Tres ciudades, tres maneras de gobernar: el almacén ordenado, el lago libre y la malla federada

Imagina tres ciudades. En la **ciudad planificada**, un alcalde con un plano decide dónde va cada calle y cada edificio, y nadie construye sin permiso: todo es ordenado, pero cada permiso espera en la misma ventanilla. En la **ciudad abierta**, cualquiera construye donde quiera y con lo que quiera: hay mucha energía, pero con el tiempo nadie sabe qué hay en cada esquina. En la **ciudad de barrios**, cada barrio tiene su alcalde y construye por su cuenta, pero todos siguen unas reglas comunes de calles, agua y señales que acordaron entre todos.

> **Imagínalo así.** Tres ciudades. El **almacén de datos** (*data warehouse*) es la ciudad planificada; el **lago de datos** (*data lake*), la ciudad abierta; la **malla de datos** (*data mesh*), la ciudad de barrios con reglas comunes. Las tres funcionan, y las tres se vuelven un problema si se las deja sin gobierno.

- El **almacén** guarda datos ya limpios y modelados, listos para responder preguntas del negocio. Se gobierna **desde el centro**: un equipo decide qué entra y cómo se llama cada cosa. Es el que usa hoy Alimentos Ejemplo.
- El **lago** guarda todo tal como llega (tablas, archivos, registros, documentos) y lo ordena al leer. Es barato y flexible. Si nadie lo gobierna, se convierte en un pantano.
- La **malla** reparte la propiedad de los datos entre los **dominios de datos** del negocio (cliente, producto, proveedor, empleado, finanzas), que los publican como productos, sobre una plataforma común y con reglas acordadas. Se gobierna **de forma federada**.

*Diagrama: **Tres ciudades, tres gobiernos.** Tres recuadros: el almacén (ciudad planificada: un equipo central decide, los datos entran limpios, gobierno desde el centro), el lago (ciudad abierta: entra todo, se ordena al leer, sin catálogo ni dueños se vuelve pantano) y la malla (ciudad de barrios: cada dominio publica sus productos, con reglas comunes y gobierno federado). Al pie, una nota: el lakehouse junta el almacén y el lago en una sola plataforma.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/14-arquitecturas-y-ciclo-de-vida.html#14-diagrama-1))

Fíjate en que ninguna de las tres arquitecturas responde la pregunta de Gabriela por sí sola. Lo que cambia entre una y otra es **dónde está el responsable**: en el centro, en cada zona o en cada dominio. Sin responsable en ninguna parte, el problema es el mismo en las tres. El laboratorio de este capítulo lo muestra con «ventas diarias».

> **Laboratorio interactivo: Tres arquitecturas, tres gobiernos**
>
> Elige una arquitectura (almacén, lago o malla) y mira quién responde, para el conjunto de datos «ventas diarias», por la calidad, por el catálogo y por la retención. Después desmarca «Con dueños nombrados y catálogo» y mira qué queda: las tres preguntas sin respuesta, en cualquiera de las tres arquitecturas. El laboratorio dice también lo que cuesta y lo que da cada una.
>
> Se usa en la página: https://aaramirez.github.io/ciclo-de-vida-del-dato/14-arquitecturas-y-ciclo-de-vida.html#14-lab-1

## Data warehouse y lakehouse: dónde se aplican la calidad, el catálogo y la retención

En un **almacén** clásico, casi todo el gobierno ocurre en un lugar: la carga. Los datos se extraen de los sistemas de origen (el ERP, *Enterprise Resource Planning*, sistema de gestión de la empresa, y el CRM, *Customer Relationship Management*, sistema de clientes y oportunidades, en Alimentos Ejemplo), se transforman y se cargan en tablas ya modeladas. Si una regla de calidad falla, se ve **antes** de que el dato llegue al tablero. El catálogo describe tablas que ya tienen una estructura. Y la retención se aplica sobre tablas, con un calendario como el del [capítulo 5](https://aaramirez.github.io/ciclo-de-vida-del-dato/05-archivo-retencion-eliminacion.html).

Un **lakehouse** (palabra formada con *lake* y *warehouse*, almacén y lago) mezcla las dos cosas: archivos baratos en un almacenamiento de objetos, pero con tablas, transacciones y versiones por encima, como en Delta Lake, Apache Iceberg o Apache Hudi, que son formatos abiertos de tabla. Por eso suele organizarse en **zonas** (cruda, limpia y de consumo, o «bronce, plata y oro», como las llama «Ingeniería de datos»). Y por eso el gobierno se reparte por zona:

- **Zona cruda.** Guarda los datos tal como llegaron. Aquí la regla es que **nadie la edita** y que su retención es **corta**: es la zona más peligrosa porque ahí queda todo, incluido lo que no debía guardarse.
- **Zona limpia.** Aquí se aplican las **reglas de calidad** del [capítulo 9](https://aaramirez.github.io/ciclo-de-vida-del-dato/09-calidad-del-dato.html), se unifican los duplicados y se usa el glosario de negocio. Es donde el *steward* tiene más trabajo.
- **Zona de consumo.** Aquí se publican los conjuntos que se usan: tablas, vistas, productos. Es donde viven el **contrato de datos**, el acceso por rol, las etiquetas de clasificación del [capítulo 13](https://aaramirez.github.io/ciclo-de-vida-del-dato/13-seguridad-y-cumplimiento.html) y el catálogo.

El catálogo y el linaje recorren todas las zonas, y cada zona tiene su propio plazo de retención. La plataforma ayuda, pero las preguntas son las de siempre: ¿qué nivel de clasificación tiene cada tabla?, ¿quién es su dueño?, ¿cuándo se borra?

*Diagrama: **Dónde se aplica cada control.** De izquierda a derecha: las fuentes (ERP, CRM, punto de venta), la zona cruda (retención corta, nadie la edita), la zona limpia (reglas de calidad y glosario) y la zona de consumo (contrato de datos, acceso por rol y etiquetas). Debajo, dos barras que cruzan todas las zonas: el catálogo con el linaje, y la retención, con su plazo y su forma de borrar en cada zona. En un almacén clásico solo existe la zona de consumo.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/14-arquitecturas-y-ciclo-de-vida.html#14-diagrama-2))

Los productos del mercado se agrupan aquí: BigQuery, Snowflake y Redshift son almacenes; Databricks (con Delta Lake) y los servicios sobre Apache Iceberg son lakehouses; y todos ofrecen funciones de gobierno (etiquetas, enmascaramiento, control de acceso) que se nombran en [el capítulo 16](https://aaramirez.github.io/ciclo-de-vida-del-dato/16-tecnologia-del-gobierno.html). Citados como ejemplos públicos, sin recomendar ninguno.

## El pantano de datos: un lago sin catálogo ni dueños

Un lago sin gobierno se llama **pantano de datos** (*data swamp*). Se parece a una bodega con todas las cajas sin etiqueta: hay de todo, pero nadie encuentra nada ni se atreve a tirar nada. El pantano aparece cuando se cumplen tres condiciones a la vez:

- **No hay catálogo**: se busca por el nombre de la carpeta (`ventas_final`, `ventas_final_v2`, `ventas_NO_BORRAR`).
- **No hay dueños**: cuando una tabla falla, nadie responde.
- **No hay plazo de retención**: los archivos se acumulan porque nadie sabe si se pueden borrar.

Es el mismo problema de la hoja `clientes_vip_final_v3.xlsx` del [capítulo 3](https://aaramirez.github.io/ciclo-de-vida-del-dato/03-capturar-y-almacenar.html), pero con terabytes y con una factura de almacenamiento. El pantano **no es un defecto del lago**: es lo que pasa en cualquier arquitectura cuando falta gobierno. Un almacén también puede pudrirse si nadie documenta las tablas.

*Diagrama: **Lago gobernado y pantano.** A la izquierda, el lago gobernado: los archivos llegan con dueño nombrado, se inscriben en el catálogo con su definición y etiqueta, se usan con reglas de acceso y de retención, y se sabe qué hay y se puede borrar. A la derecha, el pantano: llegan sin dueño, sin catálogo, se acumulan sin plazo ni borrado, y nadie sabe qué hay ni de quién es.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/14-arquitecturas-y-ciclo-de-vida.html#14-diagrama-3))

Un lago se salva con tres hábitos baratos y casi ninguno técnico: **nada entra sin dueño nombrado**, **nada se usa sin estar en el catálogo** y **nada se guarda sin un plazo**. Los tres son reglas de gobierno y las puede aplicar una persona antes que una herramienta.

## Malla de datos: los cuatro principios de Zhamak Dehghani, con gobierno federado y datos como producto

La **malla de datos** (*data mesh*) la propuso Zhamak Dehghani en un artículo de mayo de 2019 en el sitio de Martin Fowler, y desarrolló sus cuatro principios en otro de diciembre de 2020. Nace de un problema parecido al de las empresas grandes: un equipo central de datos que no da abasto, que traduce datos de áreas que no conoce y se vuelve cuello de botella. Su respuesta son **cuatro principios**:

1. **Propiedad y arquitectura descentralizadas por dominio** (*domain-oriented decentralized data ownership and architecture*). Cada dominio del negocio es dueño de sus datos. En Alimentos Ejemplo, Marcela responde por cliente, Federico por producto, Sebastián por proveedor, Julieta por empleado y Valeria por finanzas.
2. **Datos como producto** (*data as a product*). Lo que un dominio publica se trata como un producto, con una persona responsable y con compromisos con quien lo consume.
3. **Infraestructura de datos de autoservicio como plataforma** (*self-serve data infrastructure as a platform*). Un equipo de plataforma da herramientas comunes para que los dominios publiquen y consuman sin pedir favores.
4. **Gobernanza computacional federada** (*federated computational governance*). Las reglas comunes las acuerdan los dominios entre todos, y se **verifican de forma automática** en la plataforma, no con un papel.

*Diagrama: **Los cuatro principios de la malla.** Cuatro recuadros: propiedad por dominio (cada dominio es dueño de sus datos), datos como producto (con dueño, definición, calidad prometida y contrato), plataforma de autoservicio (herramientas comunes para publicar sin pedir favores) y gobierno federado (reglas acordadas entre todos y verificadas de forma automática). Fuente: Zhamak Dehghani, 2020.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/14-arquitecturas-y-ciclo-de-vida.html#14-diagrama-4))

El cuarto principio es el que más se parece a lo que ya hizo Gabriela. Su **comité de gobierno del dato**, con los cinco dueños de dominio, Ricardo y ella, es un gobierno federado en pequeño: las reglas comunes (clasificación, glosario, semáforo de calidad) se acuerdan juntos y las aplica cada dominio. Lo que la malla agrega es que esas reglas se vuelvan **código** que la plataforma verifica sola, por ejemplo, que un producto no se publique sin dueño ni etiqueta.

Conviene una advertencia honesta. La malla es una idea de **organización** antes que una tecnología: exige que los dominios tengan personas capaces de producir datos, y una plataforma madura. Con un solo equipo de datos y poca gente en cada área, repartir la propiedad es repartir trabajo que nadie más sabe hacer. Lo que sí sirve a cualquier escala es lo que está en medio de los cuatro principios: dueños con nombre, datos como producto y reglas comunes que se verifican.

## Datos como producto: dueño, definición, calidad prometida y contrato de datos

Un **producto de datos** (*data product*) es un conjunto de datos publicado para que otros lo usen, con alguien que responde por él. La diferencia con una tabla suelta es la de un puesto en el mercado con su etiqueta, su vendedor y su garantía, frente a una caja en la bodega sin nombre. Para que una tabla sea un producto necesita cuatro cosas, además del **contrato**:

- **Dueño**: una persona con nombre que responde por el producto.
- **Definición**: qué cuenta y qué no, en palabras del negocio, y con la misma definición que el glosario del [capítulo 12](https://aaramirez.github.io/ciclo-de-vida-del-dato/12-metadatos-catalogo-linaje.html).
- **Calidad prometida**: un umbral medible, con el semáforo del curso: verde desde 98 %.
- **Plazo de actualización**: cada cuánto se renueva y cuándo está listo.

El **contrato de datos** (*data contract*), que presentó [el capítulo 4](https://aaramirez.github.io/ciclo-de-vida-del-dato/04-usar-y-transformar.html), es el acuerdo que ata esas promesas: qué campos tiene el producto, de qué tipo, qué calidad, con qué frecuencia y con qué aviso se cambia. Si el productor lo cambia sin avisar, el consumidor se entera cuando el tablero se rompe. En la práctica, un contrato se escribe en un archivo de texto que una herramienta puede verificar; el **Open Data Contract Standard** (ODCS), del proyecto Bitol de la Linux Foundation, es una especificación abierta para eso, y las pruebas de **contrato de modelo** de dbt hacen una verificación parecida de columnas y tipos. DataHub, por su parte, trae una entidad llamada *Data Product*, con dominio, dueños y los activos que lo forman. Los tres son ejemplos públicos; lo que importa aquí es lo que el contrato dice, no la herramienta.

El producto de este capítulo es «ventas diarias». Se construye sobre `dw.fact_ventas`, y los tres consumidores son los del linaje del curso: el tablero «Ventas · noviembre 2026», el informe «Cierre mensual de Finanzas» y el modelo «Riesgo de abandono». Su dueña es **Valeria Saavedra**, del dominio finanzas, y **Tomás Quintero**, que ya cuida las cifras de ventas, es el *steward*. La calidad prometida, 98 %, es creíble: en el tablero de calidad de noviembre, finanzas está en 99,5 % (verde).

*Diagrama: **Ficha de «ventas diarias».** Arriba, la fuente: facturas del ERP, con la carga nocturna de las 02:00. En el centro, la ficha del producto: dueña Valeria Saavedra, *steward* Tomás Quintero, definición de ventas netas facturadas del día en USD sin impuestos, calidad prometida de al menos 98 %, actualización cada noche y lista antes de las 7:00, y contrato con campos, tipos y aviso de cambios. Abajo, tres consumidores: el tablero «Ventas · noviembre 2026», el informe «Cierre mensual de Finanzas» y el modelo «Riesgo de abandono».* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/14-arquitecturas-y-ciclo-de-vida.html#14-diagrama-5))

> **Laboratorio interactivo: Ficha de un producto de datos**
>
> Completa la ficha de «ventas diarias»: elige el dueño, la definición, la calidad prometida y el plazo de actualización, y marca el contrato. El laboratorio muestra la ficha y marca cada campo según si lo resuelve bien o deja una pregunta sin respuesta para quien consume el dato. Al final dice si «ventas diarias» cumple como producto, si casi lo cumple o si todavía es solo una tabla.
>
> Se usa en la página: https://aaramirez.github.io/ciclo-de-vida-del-dato/14-arquitecturas-y-ciclo-de-vida.html#14-lab-2

### Práctica (en la terminal): ¿Qué dominios podrían publicar hoy un producto de datos con calidad prometida?

*Esta sección tiene código; si no programas, lee este primer párrafo, mira la salida de ejemplo y salta al laboratorio.* Un producto promete una calidad, y la promesa solo es creíble si el dominio hoy la cumple. La práctica corre el tablero de calidad de noviembre de `cvd-ejemplo`, que se descarga una sola vez con las instrucciones del [capítulo 1](https://aaramirez.github.io/ciclo-de-vida-del-dato/01-el-dato-como-activo.html) y el `README.md` del proyecto. Desde la carpeta `cvd-ejemplo`:

```
# Windows
python -m cvd calidad --tablero

# macOS y Linux
python3 -m cvd calidad --tablero
```

La primera parte de la salida real:

```
Tablero de calidad · 2026-11 (semáforo: verde ≥ 98,0 %, ámbar ≥ 95,0 %, rojo debajo)

dominio    exactitud  completitud  oportunidad  consistencia  unicidad  validez  promedio  
---------  ---------  -----------  -----------  ------------  --------  -------  ----------
cliente    96,2 Á     91,5 R       88,0 R       93,4 R        90,6 R    94,1 R   92,3 rojo 
producto   99,1 V     98,7 V       97,5 Á       98,9 V        99,6 V    99,2 V   98,8 verde
proveedor  97,8 Á     95,2 Á       93,1 R       96,0 Á        89,0 R    97,4 Á   94,8 rojo 
finanzas   99,7 V     99,5 V       98,8 V       99,3 V        99,9 V    99,6 V   99,5 verde
empleado   98,5 V     97,9 Á       95,4 Á       98,1 V        99,8 V    98,7 V   98,1 verde
(V = verde, Á = ámbar, R = rojo)
```

1. Para cada dominio, anota si hoy podría prometer «al menos 98 %» sin romper la promesa en el primer mes (la columna «promedio»).
2. Mira las seis dimensiones de `producto` y `empleado`: ambos tienen promedio verde, pero cada uno tiene dimensiones en ámbar. ¿Qué prometerías en el contrato de cada uno?
3. Mira `cliente` y `proveedor`: están en rojo. ¿Qué tendría que pasar antes de publicarlos como productos?

**Qué observar:** que solo `finanzas` (99,5 %), `producto` (98,8 %) y `empleado` (98,1 %) están en verde, y que `cliente` (92,3 %) y `proveedor` (94,8 %) están en rojo. Un contrato no sirve para esconder la calidad: obliga a decirla, y un dominio en rojo no debe prometer lo que no cumple. Observa también que un promedio verde puede esconder una dimensión en ámbar, como la oportunidad de `empleado` (95,4 %). Los datos son una muestra sintética del ejemplo, no la empresa entera.

## Retención y eliminación en un lakehouse: tablas versionadas, historia de cambios y borrado real

Las tablas de un lakehouse **guardan versiones**: cada cambio queda registrado y se puede «viajar en el tiempo» a cómo estaba la tabla ayer. Es una gran ventaja para auditar y corregir errores. Pero es un problema para el borrado: **el dato borrado sigue en una versión vieja**. El cliente que pide su supresión desaparece de la tabla actual, pero su fila sigue en los archivos de las versiones anteriores, hasta que alguien limpie esas versiones.

Piensa en el libro de contabilidad de antes, en el que un error no se borraba con goma sino que se tachaba con una línea y se escribía la corrección al lado. Así funcionan, a propósito, los formatos de tabla: tachan, no borran. En términos de gobierno, esto cambia tres cosas:

- **Borrar es un proceso de varios pasos**, no una orden. Primero se marca la fila como borrada, después se reescriben los archivos sin ella (**compactación**) y por último se **limpian las versiones viejas** (en Delta, con `VACUUM`; en Iceberg, con la expiración de *snapshots*, es decir, de versiones guardadas). Solo tras el último paso el dato desaparece del disco.
- **El plazo de retención de las versiones es una decisión de gobierno.** Cuanto más atrás se pueda viajar en el tiempo, más tiempo vive el dato «borrado». Hay que elegir entre auditar con una historia larga y borrar con rapidez, y esa elección la hace el dueño con el área jurídica, no el ingeniero por omisión.
- **Las otras copias no se enteran.** La zona cruda, las copias de seguridad, las réplicas y los informes ya exportados tienen su propio ciclo, como se vio en [el capítulo 5](https://aaramirez.github.io/ciclo-de-vida-del-dato/05-archivo-retencion-eliminacion.html). Una técnica que se usa para las columnas más sensibles es el **borrado criptográfico** (*crypto-shredding*): se cifran los datos de cada persona con su propia llave y borrar a la persona es destruir su llave.

*Diagrama: **Cómo se borra de verdad en un lakehouse.** Cuatro pasos en columna: llega el pedido de supresión (un DELETE sobre la tabla); la fila deja de verse, aunque el archivo original sigue ahí; la compactación reescribe los archivos sin la fila; y la limpieza de versiones viejas (`VACUUM` en Delta o la expiración de *snapshots* en Iceberg) borra del disco lo antiguo. Aparte, y con su propio plazo, quedan la capa cruda, las copias de seguridad y los informes.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/14-arquitecturas-y-ciclo-de-vida.html#14-diagrama-6))

Cómo se hace cada paso, con los comandos de cada formato, está en [«Ingeniería de datos», capítulo 11](https://aaramirez.github.io/ingenieria-de-datos/11-retencion-archivo-y-borrado.html), y los detalles de cada herramienta, en la documentación de [Delta Lake (`VACUUM`)](https://docs.databricks.com/aws/en/delta/vacuum) y de [Apache Iceberg (mantenimiento)](https://iceberg.apache.org/docs/latest/maintenance/). Lo que le toca al gobierno es decidir el **plazo**, nombrar al **responsable** de ejecutar el borrado y guardar la **evidencia** de que se hizo, como se explicó en el capítulo 5. Y recordar la regla del [capítulo 13](https://aaramirez.github.io/ciclo-de-vida-del-dato/13-seguridad-y-cumplimiento.html): si la ley obliga a conservar el dato, no se borra, se bloquea.

## Tiempo real y nube: datos en movimiento, multi nube y datos fuera del país

Hasta aquí los datos estaban quietos en una tabla. Cuando fluyen en **tiempo real** (*streaming*), como las lecturas de los sensores de planta de Alimentos Ejemplo, o los 230 pedidos por hora de un día normal, el gobierno cambia de forma. No hay un «cierre de la noche» donde revisar: la calidad se verifica **mientras el dato pasa**, y un error se propaga más rápido. Cómo funcionan los eventos y los temas se explica en [«Ingeniería de datos», capítulo 8](https://aaramirez.github.io/ingenieria-de-datos/08-streaming.html). Para gobernar, la pregunta es la misma: ¿quién es el dueño del flujo?, ¿qué contrato tiene?, ¿cuánto se guarda?

La **nube** agrega tres preguntas más:

- **Quién es el custodio.** Si los datos viven en la nube de un proveedor, él es el custodio técnico, pero **el dueño sigue siendo la empresa**. El contrato con el proveedor debe decir dónde se guardan los datos, quién los puede ver y qué pasa al terminar.
- **Multi nube** (*multi-cloud*). Cuando una empresa usa varios proveedores, cada uno tiene sus propios controles y su propio catálogo. El gobierno necesita **una sola vista**: un catálogo y unas etiquetas que valgan en todos, o los niveles de clasificación se vuelven distintos en cada nube.
- **Datos fuera del país.** Un centro de datos en otro país puede someter esos datos a otra ley o llevarlos a transferencias internacionales. La región tiene reglas distintas, algunas con exigencias de garantías adicionales. Las explica [«Protección de datos», capítulo 11](https://aaramirez.github.io/proteccion-de-datos/11-leyes-en-el-mundo-y-la-region.html); aquí basta con que la ubicación de los datos sea una **decisión de gobierno consultada con el área jurídica**, no un detalle del contrato con el proveedor.

> **En la práctica.** Un operador de la región pasó sus datos a un lakehouse en la nube, con la promesa de «un solo lugar para todo». A los seis meses tenía tres catálogos distintos (el de la plataforma, el de la herramienta de gobierno y una hoja con «el verdadero»), y nadie sabía en cuál se registraba una columna nueva. Se resolvió cuando el comité de gobierno eligió **un** catálogo como la fuente oficial y exigió que cada tabla de la zona de consumo tuviera dueño y etiqueta antes de publicarse. La tecnología no había cambiado: cambió la regla que obligaba a usarla. (Ejemplo genérico.)

### Práctica (en el navegador): Lee los cuatro principios en el artículo de Dehghani y ubícalos en tu empresa

No necesitas registrarte. Abre en el navegador el artículo [«Data Mesh Principles and Logical Architecture»](https://martinfowler.com/articles/data-mesh-principles.html), de Zhamak Dehghani, en el sitio de Martin Fowler (en inglés). En otra pestaña, abre la documentación pública de DataHub sobre [dominios](https://docs.datahub.com/docs/domains) y [productos de datos](https://docs.datahub.com/docs/dataproducts).

1. En el artículo, busca los títulos de los cuatro principios y copia la frase que resume cada uno.
2. En la documentación de DataHub, mira qué campos tiene un producto de datos (identificador, dominio, dueños y los activos que lo forman).
3. Compara esos campos con la ficha de «ventas diarias» del laboratorio: ¿cuáles coinciden y cuáles faltan?
4. Elige un conjunto de datos de tu área y escribe quién sería su dueño, su definición y su calidad prometida.

**Qué observar:** que los cuatro principios son de organización (dominios, productos, plataforma, reglas comunes) y no de tecnología, y que los campos de un producto en una herramienta real (dueños, dominio, activos) son los de la ficha de este capítulo. Observa también qué parte de tu ficha no podrías llenar hoy: esa es la distancia entre tus datos y un producto de datos.

La idea clave: **La arquitectura cambia dónde viven los datos, pero no quién responde por ellos: el gobierno se diseña junto con la plataforma.**

### Pruébate

- **¿Por qué un lago no es en sí un pantano?**
  Respuesta: Porque el pantano aparece cuando faltan catálogo, dueños y plazos de retención, y eso puede pasar en cualquier arquitectura. Un lago con dueño nombrado, catálogo y plazos es un lago gobernado.
- **¿Cuáles son los cuatro principios de la malla de datos de Dehghani?**
  Respuesta: Propiedad y arquitectura descentralizadas por dominio, datos como producto, infraestructura de autoservicio como plataforma y gobernanza computacional federada.
- **¿Qué necesita una tabla para ser un producto de datos?**
  Respuesta: Un dueño con nombre, una definición, una calidad prometida y un plazo de actualización, atados por un contrato de datos.
- **¿Por qué `cliente` no debería publicarse hoy como producto con una promesa del 98 %?**
  Respuesta: Porque su promedio es 92,3 % (rojo) en el tablero de noviembre: prometería lo que hoy no cumple. Primero hay que corregir las causas, como se vio en el capítulo 10.
- **Un cliente pide borrar sus datos y la tabla es de un lakehouse con versiones. ¿Basta con un DELETE?**
  Respuesta: No: el DELETE hace que la fila deje de verse, pero sigue en los archivos de las versiones anteriores. Hacen falta la compactación y la limpieza de versiones viejas, y además tratar aparte la zona cruda, las copias y los informes.
- **¿Quién es el dueño de los datos que viven en la nube de un proveedor?**
  Respuesta: La empresa. El proveedor es el custodio técnico, y el contrato debe decir dónde están los datos, quién los puede ver y qué pasa al terminar.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el **formato Parquet** y por qué Delta Lake e Iceberg lo usan para guardar los datos?
   Pista: busca «Apache Parquet formato columnar para qué sirve».
2. ¿Qué es la **compactación** de una tabla Delta o Iceberg y por qué cambia el costo y la velocidad de las consultas?
   Pista: busca «delta lake optimize small files compaction».
3. ¿Qué diferencia hay entre **soberanía de datos** y **residencia de datos**?
   Pista: busca «data sovereignty vs data residency».
4. ¿Qué es un **esquema** (*schema*) de una tabla y qué pasa cuando un productor lo cambia sin avisar?
   Pista: busca «schema evolution breaking change data contract».
5. ¿Qué significa **ACID** en una tabla de lakehouse y qué garantiza cuando dos procesos escriben a la vez?
   Pista: busca «ACID transactions delta lake iceberg».

### Para saber más

- [Zhamak Dehghani: principios de la malla de datos y arquitectura lógica (inglés)](https://martinfowler.com/articles/data-mesh-principles.html) · fuente original
- [Zhamak Dehghani: de un monolito de datos a una malla de datos (inglés)](https://martinfowler.com/articles/data-monolith-to-mesh.html) · fuente original
- [DataHub: dominios (inglés)](https://docs.datahub.com/docs/domains) · ejemplo de herramienta
- [DataHub: productos de datos (inglés)](https://docs.datahub.com/docs/dataproducts) · ejemplo de herramienta
- [Open Data Contract Standard, del proyecto Bitol (inglés)](https://bitol-io.github.io/open-data-contract-standard/latest/) · estándar abierto
- [dbt: contratos de modelo (inglés)](https://docs.getdbt.com/docs/mesh/govern/model-contracts) · ejemplo de herramienta
- [Delta Lake: VACUUM en la documentación de Databricks (inglés)](https://docs.databricks.com/aws/en/delta/vacuum) · referencia
- [Apache Iceberg: mantenimiento de tablas (inglés)](https://iceberg.apache.org/docs/latest/maintenance/) · referencia
- [«Ingeniería de datos»: retención, archivo y borrado](https://aaramirez.github.io/ingenieria-de-datos/11-retencion-archivo-y-borrado.html) · curso hermano
