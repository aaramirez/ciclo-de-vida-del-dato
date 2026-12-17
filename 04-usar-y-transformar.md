---
titulo: "Uso, compartición y transformación: cuando el dato se mueve y cambia"
curso: "Ciclo de vida y gobierno del dato: de la captura a la eliminación"
posicion: "Capítulo 04 de 16"
url: https://aaramirez.github.io/ciclo-de-vida-del-dato/04-usar-y-transformar.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Uso, compartición y transformación: cuando el dato se mueve y cambia

*Cuando Gabriela Ferreyra sigue la cifra de «clientes activos» hasta su origen descubre que no la falsifica nadie: cada paso cambió un poquito su significado y ninguno dejó rastro. Este capítulo explica qué le pasa a un dato cuando se comparte, se copia y se transforma, cómo se acuerda lo que se puede hacer con él, qué es un contrato de datos y qué cambia cuando muchas más personas, y una IA, le hacen preguntas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ciclo-de-vida-del-dato/04-usar-y-transformar.html.

**Gabriela Ferreyra**, jefa de datos y gobierno del dato de **Alimentos Ejemplo** (una empresa ficticia, con datos sintéticos), ya sabe que Finanzas cuenta 200.000 clientes activos y Comercial, 231.500. Esta semana hace lo que haría un detective: toma la cifra del tablero «Ventas · noviembre 2026» de **Tomás Quintero** y la sigue hacia atrás, paso por paso, hasta el sistema donde nació. Lo que encuentra no es un error grande sino cinco pequeños, cada uno razonable, y ninguno anotado en ninguna parte. Este capítulo trata de esa parte del ciclo en la que el dato **se mueve y cambia**: las etapas de **uso y compartición** y de **transformación**, la tercera y la cuarta de las siete que presenta el capítulo [2](https://aaramirez.github.io/ciclo-de-vida-del-dato/02-etapas-del-ciclo.html). Cómo nace y se guarda se vio en el capítulo [3](https://aaramirez.github.io/ciclo-de-vida-del-dato/03-capturar-y-almacenar.html); cómo se archiva y se borra, en el [5](https://aaramirez.github.io/ciclo-de-vida-del-dato/05-archivo-retencion-eliminacion.html).

## La receta que se copia de mano en mano: qué le pasa al dato cuando cambia de dueño

> **Imagínalo así.** La receta de la abuela. La abuela dicta «un poco de sal»; la tía la copia como «una cucharada»; la prima, que no tiene cucharas, la pasa a gramos; el primo la teclea en una hoja y borra «hasta que se vea bien». Cuatro copias después la receta sigue pareciendo la misma, pero sabe distinto, y nadie sabe en cuál copia cambió. Con los datos pasa igual: cada persona o programa que lo toma lo interpreta, lo ajusta y lo pasa.

Un dato tiene un **dueño del dato** (*data owner*), la persona del negocio que responde por él y decide quién lo usa. Mientras vive en su sistema de origen (el **ERP**, *Enterprise Resource Planning*, planificación de recursos empresariales; o el **CRM**, *Customer Relationship Management*, gestión de la relación con clientes), su significado es claro porque lo rodea el contexto: quién lo capturó, con qué formulario, bajo qué regla. Cuando viaja a otro sistema, otra hoja o otro informe, ese contexto se queda atrás si nadie lo lleva. Un número de 200.000 sin su definición es un número que cada lector completa a su manera.

Por eso en gobierno del dato se habla de **linaje** (*data lineage*): el registro del camino que recorre un dato desde su origen hasta cada lugar donde se usa, con lo que le pasó en cada paso. Es el equivalente a la libreta donde alguien anotó cada copia de la receta. El linaje a fondo, con sus estándares, es del capítulo [12](https://aaramirez.github.io/ciclo-de-vida-del-dato/12-metadatos-catalogo-linaje.html); aquí basta una idea: **cada vez que el dato cambia de sistema o de forma debe quedar anotado qué cambió, por qué y quién lo mantiene**.

El linaje de «clientes activos» en Alimentos Ejemplo es corto y por eso sirve de modelo. Las tablas `erp.facturas` (del ERP, de Finanzas) y `crm.cuentas` (del CRM, de Comercial) entran a una **carga nocturna** a las 02:00 que las lleva al **almacén de datos** (*data warehouse*), a las tablas `dw.dim_cliente` y `dw.fact_ventas`. De ahí sale una vista, `dw.v_clientes_activos`, y tres consumidores la leen: la tarjeta «Clientes activos» del tablero de Tomás, el informe «Cierre mensual de Finanzas» y el modelo «Riesgo de abandono» del equipo de analítica. Si la definición de la vista cambia, cambian las tres cosas a la vez, y los tres consumidores deberían enterarse.

*Diagrama: **El viaje de «clientes activos».** De arriba abajo: las tablas de origen (`erp.facturas` y `crm.cuentas`), la carga nocturna de las 02:00, las dos tablas del almacén, la vista `dw.v_clientes_activos` y los tres consumidores (la tarjeta del tablero de Tomás, el informe «Cierre mensual de Finanzas» y el modelo «Riesgo de abandono»). Una banda inferior recuerda que cada flecha debe tener su ficha de rastro: qué cambia, por qué y quién la mantiene.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/04-usar-y-transformar.html#04-diagrama-1))

El primer laboratorio reproduce el viaje de la cifra con cinco pasos reales y te deja decidir, paso por paso, si se hace con rastro o sin él.

> **Laboratorio interactivo: Teléfono descompuesto**
>
> La cifra de «clientes activos» pasa por cinco transformaciones: derivar la regla de «activo», unificar duplicados, enriquecer con la región, agregar por periodo y anonimizar para analítica. En cada paso elige «con rastro» (una ficha dice qué se hizo y con qué regla) o «sin rastro» (alguien lo hace de memoria). Mira en qué paso cambia el significado y cuánto se aleja la cifra final de los 200.000 correctos. Con todos los pasos sin rastro llegas a 231.500, la cifra de Comercial.
>
> Es el viaje de «clientes activos» de Alimentos Ejemplo (empresa ficticia, datos sintéticos). Cada paso puede hacerse «con rastro» (una ficha dice qué se hizo, con qué regla y quién) o «sin rastro» (alguien lo hace de memoria). Los 31.500 de diferencia son los del caso del curso: 12.600 clientes sin compras en un año que siguen marcados «activo» y 18.900 registros duplicados.
>
> Se usa en la página: https://aaramirez.github.io/ciclo-de-vida-del-dato/04-usar-y-transformar.html#04-lab-1

Lo que muestra el laboratorio es lo más importante del capítulo: **la mala cifra casi nunca viene de una equivocación grande**. Viene de una cadena de decisiones razonables que nadie escribió. Y el costo de no haberlas escrito aparece mucho después, el día en que dos informes no coinciden y hay que reconstruir de memoria qué se hizo.

## Compartir: dentro del área, entre áreas, con terceros y con reguladores

**Compartir** un dato es darle acceso a alguien que no es su dueño. Cuanto más lejos del dueño está quien lo recibe, más condiciones se piden y menos control queda. Conviene distinguir cuatro destinos:

- **Dentro del área.** Comercial comparte la lista de clientes con sus vendedores. El dueño es el mismo, el acceso se da por rol (cada persona ve lo que su puesto necesita) y el dato aparece en el **catálogo de datos** (*data catalog*), el inventario donde se anotan qué datos existen, qué significan y quién responde por ellos.
- **Entre áreas.** Finanzas y Comercial usan la misma cifra de clientes. Se pide al dueño del **dominio de datos** (*data domain*, un área temática de datos con un responsable, como cliente, producto o proveedor) y, sobre todo, se usa **una definición compartida**: sin ella, compartir el número es compartir el desacuerdo.
- **Con terceros.** Un proveedor de reparto necesita las direcciones de entrega. Aquí se firma un contrato, se declara la finalidad, se entrega solo lo necesario y se acuerda qué pasa al terminar (devolver o borrar). Lo que no queda escrito no se puede exigir.
- **Con reguladores.** La autoridad tributaria o un supervisor piden información. Es una obligación, no una decisión comercial: se entrega lo que la norma exige, ni más ni menos, y se deja registro de qué se envió, cuándo y quién lo aprobó.

*Diagrama: **Cuatro formas de compartir.** Cuatro columnas de izquierda a derecha, de más cerca a más lejos del dueño: dentro del área, entre áreas, con terceros y con reguladores. Cada una trae un ejemplo de Alimentos Ejemplo y tres cosas que se exigen. Una flecha superior indica que, cuanto más lejos va el dato, más condiciones y menos control.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/04-usar-y-transformar.html#04-diagrama-2))

Dos aclaraciones. Primera: **no todo dato se comparte igual**. Un agregado de ventas por mes (nivel Interno) viaja casi sin trámite; el correo de un cliente (Confidencial, porque es un dato personal) exige condiciones; la fórmula de una receta (Secreto) casi nunca sale. Esos niveles de clasificación se explican en el capítulo [13](https://aaramirez.github.io/ciclo-de-vida-del-dato/13-seguridad-y-cumplimiento.html). Segunda: lo que cada ley de datos personales exige para compartir con un tercero o con una autoridad cambia por país y se confirma con el área jurídica; el curso de [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/) las recorre a fondo.

> **Laboratorio interactivo: ¿Se puede compartir?**
>
> Elige un dato (por ejemplo, el correo y el teléfono de los clientes), un destino (otra área, un proveedor o un regulador) y un propósito (operar, hacer algo distinto o cumplir la ley). El laboratorio muestra el nivel de sensibilidad, el dueño que debe aprobar y las condiciones que se exigen. El botón «El caso de Andrea Salas» deja puesto el ejemplo que se estudia más abajo.
>
> Alimentos Ejemplo es una empresa ficticia y los datos son sintéticos. Las condiciones son una regla de ejemplo del curso: lo que exige la ley de cada país se confirma con el área jurídica. Los niveles son los de la clasificación del capítulo 13: Público, Interno, Confidencial y Secreto.
>
> Se usa en la página: https://aaramirez.github.io/ciclo-de-vida-del-dato/04-usar-y-transformar.html#04-lab-2

## Acuerdos de uso, contratos de datos (*data contracts*) y licencias

Un dato se comparte sobre la base de un acuerdo. Hay tres clases, de la más informal a la más precisa.

Un **acuerdo de uso** (*data sharing agreement*) es un texto, interno o con un tercero, que dice para qué se puede usar un conjunto de datos, quién puede verlo, cuánto tiempo y qué pasa al terminar. Es la política de retención y de acceso del capítulo [7](https://aaramirez.github.io/ciclo-de-vida-del-dato/07-roles-y-politicas.html) puesta en el caso concreto de una entrega.

Una **licencia** (*license*) es el permiso, con condiciones, para usar un dato que es de otro. Se ve sobre todo cuando se publican o se reciben datos de fuera: datos abiertos de un gobierno, listas de precios de un proveedor, información de una asociación sectorial. Existen licencias pensadas para datos, como las de [Creative Commons](https://creativecommons.org/share-your-work/cclicenses/) y las de [Open Data Commons](https://opendatacommons.org/licenses/), que dicen si se puede copiar, modificar, usar con fines comerciales y si hay que citar al autor. La regla práctica: **antes de mezclar un dato de fuera con los propios, lee qué permite su licencia**.

Un **contrato de datos** (*data contract*) es un acuerdo escrito, entre quien produce un conjunto de datos y quienes lo consumen, sobre qué significa, qué forma tiene, qué calidad se promete y cómo se avisan los cambios. Es la misma idea que un contrato de servicios, aplicada a una tabla o a una vista. Sirve para el problema que acabas de ver: si el productor cambia la definición de «activo» y los consumidores no se enteran, las cifras se rompen sin que nadie lo decida.

*Diagrama: **La ficha de un contrato de datos.** A la izquierda, el productor (la oficina de datos, que mantiene la vista `dw.v_clientes_activos`) dice «yo prometo». A la derecha, los consumidores (el tablero de Tomás, Finanzas y la analítica) dicen «yo dependo». En el centro, seis partes del contrato «clientes activos», versión 1.0: qué significa, estructura, calidad prometida, servicio, equipo responsable y reglas de cambio.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/04-usar-y-transformar.html#04-diagrama-3))

Un contrato bien hecho tiene seis partes. **Qué significa**: la definición de negocio («cliente único con al menos una factura en los últimos 12 meses»). **Estructura**: las columnas, sus tipos y la llave que identifica cada fila. **Calidad prometida**: las reglas que se cumplen (por ejemplo, sin duplicados) y su semáforo. **Servicio**: cada cuánto se actualiza y a qué hora; en la jerga se llama **SLA** (*Service Level Agreement*, acuerdo de nivel de servicio). **Equipo**: quién es el dueño y quién el ***data steward*** (la persona responsable del significado y la calidad del dato). **Cambios**: con cuánta anticipación se avisa y cómo se numeran las versiones, para que un cambio que rompe a los consumidores sea una versión nueva y no una sorpresa.

Hay un estándar abierto para escribirlos: el **Open Data Contract Standard** (ODCS, estándar abierto de contratos de datos), del proyecto **Bitol** (la comunidad abierta que lo mantiene), que se publica bajo la fundación **LF AI & Data** (*Linux Foundation AI & Data*, la fundación de software abierto para inteligencia artificial y datos). Describe el contrato como el acuerdo entre un productor y sus consumidores, y sus secciones (fundamentos, esquema, calidad, SLA y equipo, entre otras) son las mismas seis ideas de arriba; a diciembre de 2026 su versión vigente es la 3.2.0. Con un contrato así escrito, una herramienta puede comprobar automáticamente si la tabla lo cumple, y por eso la idea se convierte en **producto de datos** (*data product*, un conjunto de datos publicado con dueño, contrato y calidad prometida para que otros lo consuman) en el capítulo [14](https://aaramirez.github.io/ciclo-de-vida-del-dato/14-arquitecturas-y-ciclo-de-vida.html). Lo que se publica de un estándar cambia; la página oficial de la práctica siguiente manda sobre este texto.

### Práctica (en el navegador): Lee un contrato de datos de verdad

Abre en el navegador la página del estándar ODCS (enlace abajo). No necesitas cuenta ni instalar nada.

1. Abre la [documentación de ODCS](https://bitol-io.github.io/open-data-contract-standard/latest/home) y busca el índice de secciones.
2. Localiza las secciones de fundamentos, esquema, calidad de datos, SLA y equipo.
3. Compara con la figura del contrato: ¿cuál de las seis partes de Alimentos Ejemplo corresponde a cada sección? ¿Cuál no tiene sección propia?

**Qué observar:** el estándar describe un contrato como un archivo de texto que una persona puede leer y un programa puede comprobar. Fíjate en qué parte pide el nombre del equipo responsable y en cuántas partes hablan de calidad y de servicio: son las promesas que más discusiones evitan. Si la página cambió desde esta redacción, manda la página.

## Transformar: limpiar, enriquecer, agregar, anonimizar y derivar

**Transformar** es cambiar la forma o el contenido de un dato para que sirva a otro uso. Casi siempre se hace por programa (el recorrido técnico, con sus herramientas, está en el curso de [Ingeniería de datos](https://aaramirez.github.io/ingenieria-de-datos/04-etl-y-elt.html)), pero la decisión de qué transformar es del negocio. Hay cinco clases:

1. **Limpiar** (*cleansing*): corregir lo que está mal escrito o repetido. «Nrte» pasa a «Norte». Riesgo: perder el valor original; la buena práctica es **añadir una columna limpia y dejar la original**.
2. **Enriquecer** (*enrichment*): agregar información de otra fuente. A partir de la ciudad se añade la región con una tabla de referencia. Riesgo: que esa tabla esté mal o desactualizada.
3. **Agregar** (*aggregation*): resumir muchos registros en pocos. Los 83.300 pedidos de noviembre se vuelven unos 2.780 al día. Riesgo: esconder los extremos (un día de 9.000 pedidos desaparece en el promedio) y no poder volver al detalle.
4. **Anonimizar** (*anonymization*) o **seudonimizar** (*pseudonymization*): quitar o reemplazar lo que identifica a una persona. Cambiar el nombre por un código es seudonimizar; si alguien conserva la tabla de equivalencias, la persona sigue siendo identificable. Riesgo: creer que un dato está anonimizado cuando se puede reidentificar. Cómo hacerlo de verdad está en [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/13-anonimizar-de-verdad.html).
5. **Derivar** (*derivation*): calcular un dato nuevo a partir de otros. «Cliente activo» no existe en ningún formulario: se deriva de las facturas. Riesgo: cambiar la definición sin avisar, que es exactamente lo que le pasó a la cifra de Comercial.

*Diagrama: **Cinco transformaciones.** Cinco tarjetas: limpiar («Nrte» pasa a «Norte»), enriquecer (se añade la región a partir de la ciudad), agregar (83.300 pedidos de noviembre pasan a unos 2.780 al día), anonimizar (el nombre pasa a un código) y derivar (de facturas a «cliente activo»). Cada una trae su riesgo principal, y una banda inferior recuerda que cada transformación deja su ficha: qué se hizo, con qué regla, quién y cuándo.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/04-usar-y-transformar.html#04-diagrama-4))

Una transformación es a la vez un riesgo y una oportunidad. Es una oportunidad porque un dato bien limpio y bien derivado vale más que el crudo. Es un riesgo porque cada una es una decisión de significado. La disciplina que pide el gobierno del dato no es transformar menos sino **transformar con ficha**: una línea que diga qué, con qué regla, quién y cuándo, guardada junto al resultado.

*Esta sección tiene código; si no programas, lee el primer párrafo de la práctica y salta al laboratorio.*

### Práctica (en la terminal): Mira una transformación pendiente: las regiones mal escritas

Con la tabla de 200 clientes de ejemplo (el capítulo [1](https://aaramirez.github.io/ciclo-de-vida-del-dato/01-el-dato-como-activo.html) explica cómo descargar el proyecto `cvd-ejemplo`, y su `README.md` manda si algo difiere), vas a perfilar la columna `region` para ver qué haría falta limpiar. Desde la carpeta `cvd-ejemplo`:

```
# Windows (PowerShell)
python -m cvd perfil clientes-ejemplo.csv

# macOS y Linux
python3 -m cvd perfil clientes-ejemplo.csv
```

1. En la salida, busca la fila de `region` y lee la columna «distintos».
2. Abre `datos/clientes-ejemplo.csv` en una hoja de cálculo y filtra la columna `region`: anota los valores que aparecen.
3. Decide qué transformación aplicarías y dónde dejarías la ficha.

La salida (recortada a las líneas que importan) es esta:

```
Archivo: clientes-ejemplo.csv   Registros: 200   Columnas: 17
Sistemas de origen: CRM 78, ERP 102, POS 10, WEB 10

columna         vacíos  % vacíos  distintos  valor más común               veces
ciudad          0       0,0 %     6          Altamira                      37
region          0       0,0 %     7          Centro                        67
segmento        0       0,0 %     5          Tienda de barrio              114
```

**Qué observar:** `region` tiene 7 valores distintos, aunque la empresa solo tiene tres regiones (Norte, Centro y Sur): los otros cuatro son «centro», «norte», «sur» y «Nrte», escritos distinto. Si cuentas clientes por región sin limpiar, «centro» y «Centro» salen como dos regiones. Eso es una transformación de **limpiar**: se corrige añadiendo una columna nueva (por ejemplo, `region_limpia`) y se deja la original intacta, con una nota que diga qué regla se aplicó. El archivo es una muestra con más problemas a propósito: no extrapoles sus porcentajes a la empresa.

## El problema de las copias: extracciones a hojas de cálculo, informes por correo y versiones que se contradicen

Cada vez que alguien baja datos a una hoja, pega una tabla en un correo o exporta un informe, crea una **copia**. La copia es útil: es rápida y no necesita permiso de nadie. Pero una copia envejece sola. La fuente sigue cambiando cada día y la copia se queda con la foto del día que se sacó, y si nadie anotó la fecha, parece tan oficial como la fuente.

En Alimentos Ejemplo hay un ejemplo clásico: la hoja `clientes_vip_final_v3.xlsx` del área comercial, la **hoja de cálculo paralela** que se armó hace dos años exportando clientes del CRM, se fue completando a mano con columnas propias y se reenvía por correo cada mes. Hay un `v2` y probablemente un «final_final» en algún escritorio. Nadie sabe de qué fecha es su última carga, qué filtro se le aplicó ni quién la editó por última vez. Esa hoja es una de las causas de que las cifras de clientes no coincidan, y volverá en el capítulo [5](https://aaramirez.github.io/ciclo-de-vida-del-dato/05-archivo-retencion-eliminacion.html), porque es donde un dato borrado «sigue estando».

*Diagrama: **El problema de las copias.** En el centro, la fuente: el ERP con 200.000 clientes activos al corte del 30-11-2026. Alrededor, cuatro copias: la hoja `clientes_vip_final_v3.xlsx`, un informe en PDF enviado por correo, una extracción para una campaña (las tres con flechas punteadas, porque envejecen solas) y la copia del almacén de datos, que sí tiene carga nocturna y rastro y se marca como la copia buena.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/04-usar-y-transformar.html#04-diagrama-5))

No se resuelve prohibiendo copiar, porque la gente copiará de todos modos. Se resuelve haciendo más fácil lo correcto que lo incorrecto:

- **Una fuente publicada.** Un solo lugar (la vista `dw.v_clientes_activos`, un tablero) donde está la cifra vigente. Quien la necesita la consulta ahí.
- **Copias con fecha y caducidad.** Toda extracción lleva en el nombre y en la primera fila de dónde y de cuándo es, y se borra cuando termina su propósito.
- **Un inventario de copias.** Si se sabe dónde están, se pueden borrar cuando toca (capítulo [5](https://aaramirez.github.io/ciclo-de-vida-del-dato/05-archivo-retencion-eliminacion.html)) y se pueden gobernar. La hoja paralela, como almacén sin gobierno, se trata en el capítulo [3](https://aaramirez.github.io/ciclo-de-vida-del-dato/03-capturar-y-almacenar.html).
- **Copias con rastro.** Cuando se copia a un sistema nuevo, se registra en el catálogo y en el linaje. Herramientas abiertas como **OpenLineage**, un estándar que recoge el linaje de los datos, existen justo para eso.

## Usos secundarios: el dato que se usa para algo distinto de aquello para lo que se capturó

Un **uso secundario** (*secondary use*) es el que se le da a un dato para algo distinto de aquello para lo que se capturó. El correo de un cliente se pidió para enviarle sus facturas; usarlo para una campaña de mercadeo es otra finalidad. No es por fuerza ilegal ni malo, pero sí obliga a preguntarse si es compatible con lo que el cliente esperaba.

**Andrea Salas**, coordinadora de mercadeo, no trabaja en tecnología; es usuaria de datos. Necesita los correos de los clientes de la región Norte para lanzar una promoción de salsas. Se los pide a Gabriela. La respuesta correcta no es «sí» ni «no», sino una secuencia de tres preguntas:

1. **¿Es compatible con aquello para lo que se capturó?** El correo se pidió para enviar facturas. Si la campaña no estaba prevista, puede hacer falta una base legal nueva, por ejemplo el consentimiento del cliente. Cómo lo exige cada ley es tema del área jurídica y de [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/09-principios-de-la-proteccion-de-datos.html).
2. **¿Lo aprueba la dueña del dominio?** El correo de un cliente es del dominio **cliente**, cuya dueña es **Marcela Bustos**. Sin su aprobación, no sale.
3. **¿Se entrega solo lo necesario?** Andrea necesita correos de la región Norte, no el número fiscal ni el límite de crédito. Se entregan las columnas mínimas y con una fecha de borrado.

*Diagrama: **Un uso secundario, paso a paso.** Andrea pide los correos para una campaña. Tres preguntas en cadena: ¿es compatible con aquello para lo que se capturó? (si no, primero se pide el consentimiento), ¿lo aprueba la dueña del dominio cliente, Marcela? (si no, no se comparte) y ¿se entrega solo lo necesario? (si no, se ajusta el pedido). Solo si las tres respuestas son sí, el resultado es «se comparte con condiciones».* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/04-usar-y-transformar.html#04-diagrama-6))

El laboratorio anterior contiene este caso: elige «Correo y teléfono de los clientes», destino «otra área» y propósito «analizar o hacer una campaña», y verás que el resultado es «necesita aprobación». No es un freno: es la manera de que Andrea tenga sus correos y de que Alimentos Ejemplo pueda explicar después por qué los tenía.

## Autoservicio de datos y IA: más gente usa más datos, con más preguntas de gobierno

Hasta hace unos años, pedir un dato era pedir un favor al área de tecnología (TI): llegaba una extracción y un informe. Hoy el **autoservicio de datos** (*self-service analytics*) permite que alguien como Tomás, o la propia Andrea, arme su tablero o su consulta sin intermediario, con herramientas de inteligencia de negocios y catálogos donde se busca qué hay. Es una excelente noticia para la agilidad y un reto para el gobierno: más personas, con más acceso, hacen más copias, más transformaciones y más usos secundarios, y cada una abre las preguntas de este capítulo.

La **inteligencia artificial** (*artificial intelligence*, IA) las multiplica. Un asistente al que se le puede preguntar en lenguaje natural «¿cuántos clientes activos tenemos?» responderá lo que encuentre, y si hay dos cifras, o dos definiciones, elegirá una sin que nadie lo vea. Para que responda bien hace falta lo mismo que para una persona, pero mejor escrito: una **definición** en el **glosario de negocio** (*business glossary*, la lista de los términos del negocio con su significado oficial), un **linaje** que diga de dónde sale la cifra, un **contrato de datos** que diga qué se promete y un **control de acceso** que diga qué puede leer cada usuario, también el asistente. Cómo se conectan los datos a un asistente (contexto, bases de conocimiento y permisos) es tema de [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/) y de los capítulos [15](https://aaramirez.github.io/ciclo-de-vida-del-dato/15-datos-para-ia.html) y [16](https://aaramirez.github.io/ciclo-de-vida-del-dato/16-tecnologia-del-gobierno.html) de este curso.

> **En la práctica.** Los sistemas donde vive todo esto existen y son públicos. Para **linaje**, el proyecto abierto **OpenLineage** define un formato común para que los orquestadores y los motores de consulta informen qué datos leyeron y escribieron; los catálogos abiertos **DataHub** y **OpenMetadata** lo muestran como un mapa de tablas y columnas, y hay catálogos comerciales (Collibra, Alation, Atlan, Microsoft Purview) que hacen lo mismo. Para **contratos de datos**, el estándar abierto ODCS describe el contrato y las herramientas de calidad (como Great Expectations, capítulo [10](https://aaramirez.github.io/ciclo-de-vida-del-dato/10-medir-la-calidad.html)) pueden comprobar sus reglas. Todos aparecen aquí como ejemplos públicos del mercado, no como recomendación.

La idea clave: **Cada transformación y cada copia deben dejar rastro: un dato que viaja sin su historia pierde su significado.**

### Pruébate

- **¿Por qué cambió de significado la cifra de «clientes activos» entre Finanzas y Comercial si nadie la falsificó?**
  Respuesta: Porque en varios pasos se usó otra regla (el estado «activo» del CRM en vez de «una factura en 12 meses») y no se unificaron duplicados, y ninguno de esos cambios quedó anotado. Son 12.600 clientes sin compras en un año más 18.900 registros duplicados: 31.500 de diferencia.
- **¿Qué se exige más a medida que un dato se comparte más lejos del dueño?**
  Respuesta: Más condiciones: contrato y finalidad con terceros, obligación legal y registro con los reguladores. Y hay menos control, porque lo que sale de la empresa solo se puede exigir si quedó escrito.
- **¿Qué seis partes tiene el contrato de datos de «clientes activos» del capítulo?**
  Respuesta: Qué significa, estructura, calidad prometida, servicio (SLA), equipo responsable y reglas de cambio.
- **Andrea quiere los correos de los clientes para una campaña. ¿Qué tres preguntas se hacen antes de dárselos?**
  Respuesta: Si es compatible con aquello para lo que se capturó, si lo aprueba la dueña del dominio (Marcela) y si se entrega solo lo necesario, con fecha de borrado.
- **¿Por qué es buena práctica limpiar «Nrte» en una columna nueva y no sobre la original?**
  Respuesta: Porque así no se pierde el valor original, se puede revisar la regla y se puede volver atrás si la regla estaba mal.
- **¿Qué diferencia hay entre seudonimizar y anonimizar?**
  Respuesta: Seudonimizar reemplaza lo que identifica por un código, pero quien tenga la tabla de equivalencias puede volver a identificar a la persona; anonimizar de verdad impide reidentificarla.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué diferencia hay entre una licencia Creative Commons «BY» y una «BY-SA»?
   Pista: busca «Creative Commons licencias BY BY-SA».
2. En el versionado semántico (*semantic versioning*), ¿qué significa cada uno de los tres números de una versión como 3.2.0 y cuándo sube el primero?
   Pista: busca «semantic versioning MAJOR MINOR PATCH».
3. ¿Qué diferencia hay entre ETL y ELT?
   Pista: busca «ETL vs ELT».
4. ¿Qué es el k-anonimato y por qué no basta quitar el nombre de una tabla?
   Pista: busca «k-anonymity re-identification».

### Para saber más

- [Open Data Contract Standard (ODCS), documentación oficial](https://bitol-io.github.io/open-data-contract-standard/latest/home) · referencia
- [OpenLineage: el estándar abierto de linaje (inglés)](https://openlineage.io/) · referencia
- [DataHub: guía de linaje (inglés)](https://docs.datahub.com/docs/features/feature-guides/lineage) · referencia
- [Creative Commons: las licencias (inglés)](https://creativecommons.org/share-your-work/cclicenses/) · referencia
- [Ingeniería de datos: ETL y ELT](https://aaramirez.github.io/ingenieria-de-datos/04-etl-y-elt.html) · lectura
