---
titulo: "Metadatos, catálogo y linaje: saber qué hay, qué significa y de dónde viene"
curso: "Ciclo de vida y gobierno del dato: de la captura a la eliminación"
posicion: "Capítulo 12 de 16"
url: https://aaramirez.github.io/ciclo-de-vida-del-dato/12-metadatos-catalogo-linaje.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Metadatos, catálogo y linaje: saber qué hay, qué significa y de dónde viene

*Finanzas dice 200.000 clientes activos y Comercial dice 231.500, y las dos áreas calcularon bien: usaron palabras iguales para cosas distintas. Gabriela Ferreyra cierra el caso con tres herramientas: un glosario que fija qué significa «cliente activo», un catálogo donde cualquiera encuentra los datos y un linaje que sigue un número desde el tablero hasta los sistemas donde nace.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ciclo-de-vida-del-dato/12-metadatos-catalogo-linaje.html.

El comité de gobierno del dato de **Alimentos Ejemplo** lleva tres meses con el mismo punto en la agenda. **Valeria Saavedra**, directora financiera, presenta **200.000 clientes activos**, que son los clientes con al menos una factura en los últimos 12 meses y la cifra del tablero «Ventas · noviembre 2026» de **Tomás Quintero**. **Marcela Bustos**, gerenta comercial, presenta **231.500**, las cuentas con estado «activo» en el CRM (*Customer Relationship Management*, gestión de la relación con clientes). Los capítulos anteriores quitaron una parte del misterio: el [capítulo 11](https://aaramirez.github.io/ciclo-de-vida-del-dato/11-datos-maestros.html) mostró que 18.900 de esos registros son duplicados. Falta cerrar el caso: ponerle nombre a la otra parte y evitar que vuelva. **Gabriela Ferreyra**, jefa de datos y gobierno del dato, lo hace con **metadatos**. Todos los datos son sintéticos; las prácticas usan el proyecto `cvd-ejemplo` (cómo descargarlo está en el [capítulo 1](https://aaramirez.github.io/ciclo-de-vida-del-dato/01-el-dato-como-activo.html)) y una demostración pública en línea.

## La etiqueta del frasco y el mapa de la biblioteca: sin ellos, los datos están pero nadie los encuentra

En la despensa de una casa hay veinte frascos blancos. Si no tienen etiqueta, la harina, el azúcar y la sal se parecen, y la única manera de saber qué hay es probar. Una etiqueta dice **qué es** (harina), **de cuándo es** (fecha de vencimiento) y **de quién es** (el que la compró). Ahora imagina una biblioteca con millones de libros y sin catálogo: los libros están, pero encontrar uno depende de que el bibliotecario se acuerde. Los datos de una empresa son esa despensa y esa biblioteca.

Los **metadatos** (*metadata*) son los datos sobre los datos: la etiqueta del frasco. El **catálogo de datos** es el mapa de la biblioteca: un inventario donde se busca y se encuentra todo. El **linaje** es la historia de cada frasco: dónde se compró, quién lo trasvasó y en qué recetas se usó.

> **Imagínalo así.** La etiqueta del frasco y el mapa de la biblioteca. Un dato sin metadatos es un frasco sin etiqueta: puede ser perfecto, pero nadie se atreve a usarlo. Un catálogo es el mapa que dice en qué estante está cada libro y quién lo prestó. Y el linaje es el recibo de compra: dice de dónde vino y por quién pasó.

Sin estas tres piezas pasan cosas que ya conoces: se pierden días buscando «la tabla de clientes buena», dos informes dan cifras distintas y nadie sabe cuál creer, alguien cambia una columna y se rompe un informe que nadie sabía que la usaba, y una auditoría pide «de dónde salió este número» y la respuesta es un silencio incómodo.

## Metadatos de negocio, técnicos y operativos

Los metadatos se agrupan en tres familias, según quién los necesita y de dónde vienen:

- **Metadatos de negocio** (*business metadata*): qué significa y quién responde. La definición de «cliente activo», su dueña (Marcela), su *data steward* (Diana Cuevas, responsable del significado y la calidad del dato), su clasificación de sensibilidad, para qué se usa. Los escriben personas.
- **Metadatos técnicos** (*technical metadata*): cómo está guardado. El nombre de la tabla `dw.v_clientes_activos`, las columnas, el tipo de cada una (texto, fecha, número), de qué tablas se arma. Los extrae la herramienta.
- **Metadatos operativos** (*operational metadata*): qué le pasó. Cuándo corrió la última carga, cuántas filas trajo, si pasó las reglas de calidad del [capítulo 10](https://aaramirez.github.io/ciclo-de-vida-del-dato/10-medir-la-calidad.html), quién la consulta y con qué frecuencia. También los captura la herramienta.

*Diagrama: **Tres familias de metadatos del mismo objeto.** La vista `dw.v_clientes_activos` vista desde tres lados. De negocio: la definición (cliente único con factura en los últimos 12 meses), la dueña (Marcela Bustos), la *data steward* (Diana Cuevas) y la clasificación (Confidencial, por contener datos personales). Técnicos: el nombre de la vista, la columna `ultima_factura` de tipo fecha y las tablas con que se arma. Operativos: la última carga de las 02:00, las filas cargadas, el resultado de las reglas de calidad y quién la consulta. Una nota dice que los técnicos y los operativos los recoge la herramienta sola y que los de negocio los escriben personas.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/12-metadatos-catalogo-linaje.html#12-diagrama-1))

Esa última diferencia explica casi todo el trabajo de gobierno de metadatos. **Un catálogo se llena solo de columnas, pero no de significado.** Cuando una herramienta se conecta a una base de datos, en minutos tiene miles de tablas y columnas con sus tipos; lo que no sabe es que la columna `estado` de `crm.cuentas` solo es de fiar si alguien la actualiza cuando el cliente deja de comprar. Esa parte la escribe el dueño, el *steward* o quien conoce el negocio.

## Glosario de negocio y diccionario de datos: la definición de «cliente activo» y sus campos

Dos documentos hacen la parte humana de los metadatos, y se confunden a menudo:

- El **glosario de negocio** (*business glossary*) define los **términos** del negocio en palabras de la empresa: «cliente», «cliente activo», «venta neta», «pedido». Cada término lleva su definición, su dueño y su *steward*. Es un documento para personas de cualquier área.
- El **diccionario de datos** (*data dictionary*) describe los **campos** de una tabla: nombre, tipo, valores permitidos, definición, dueño, sensibilidad y la regla de calidad que lo vigila. Es un documento más técnico, que enlaza cada campo con el término del glosario al que corresponde.

La diferencia de 31.500 clientes es el caso perfecto de por qué hace falta un glosario. Las dos cifras estaban bien calculadas; usaban **la misma palabra para dos definiciones**. Para Finanzas, «activo» es el cliente que compró (una factura en 12 meses). Para Comercial, es el que no se ha dado de baja en el CRM (el campo `estado` dice «activo»). Y el CRM tiene 18.900 clientes repetidos. La definición que aprueba el comité resume las tres cosas:

> **Cliente activo** = cliente único, después de unificar duplicados, con al menos una factura en los últimos 12 meses.

Dueña de la definición: Marcela Bustos. *Data steward*: Diana Cuevas. Con esa definición, el CRM da 231.500 − 18.900 duplicados − 12.600 clientes que no compran hace más de un año = **200.000**, la misma cifra que Finanzas. Las dos reglas hacen falta: si solo se aplicara la de los 12 meses y no se unificaran los duplicados, el CRM daría 231.500 − 12.600 = 218.900, y los 18.900 registros repetidos seguirían inflando la cifra. No hace falta que ninguna de las dos áreas «tuviera razón»: se necesitaba una palabra con una sola definición.

*Diagrama: **De 231.500 a 200.000.** Cuatro barras en cascada: la cifra de Comercial (231.500 cuentas con estado «activo» en el CRM), menos 18.900 registros duplicados, menos 12.600 clientes sin compras hace más de un año, y el resultado, 200.000, que es la cifra de Finanzas y la definición del comité. Una cota arriba marca la diferencia total de 31.500 clientes, y el pie dice que las dos cifras estaban bien calculadas y lo que cambiaba era la definición.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/12-metadatos-catalogo-linaje.html#12-diagrama-2))

Una ficha buena de término tiene estos campos: **término**, **definición**, **ejemplo y contraejemplo**, **sinónimos que se rechazan** (por ejemplo, «cliente vigente» o «cliente vivo»), **dueño**, ***steward***, **fuente de cálculo** (de dónde sale la cifra), **fecha de aprobación** y **términos relacionados**. Dos reglas de uso: un término tiene **un solo** dueño, y si dos áreas lo usan de modo distinto, se les da nombres distintos («cliente con cuenta activa» y «cliente activo»).

> **Laboratorio interactivo: Glosario en conflicto**
>
> Elige entre tres definiciones de «cliente activo»: la de Comercial (estado «activo» en el CRM), la de Finanzas (al menos una factura en 12 meses, sin unificar duplicados) y la del comité (cliente único con factura en 12 meses). Mira qué cifra da cada área con cada una, y cómo la cascada baja de 231.500 a 200.000 solo con la tercera. Fíjate en que la opción B deja 18.900 de diferencia: el CRM da 218.900 porque solo quita los clientes sin compras y no los duplicados.
>
> Los números son los del caso de Alimentos Ejemplo (sintéticos): 231.500 cuentas con estado «activo» en el CRM, de las cuales 18.900 son registros duplicados y 12.600 son clientes sin compras hace más de un año; el resto, 200.000, son clientes únicos con al menos una factura en los últimos 12 meses. Para el ejemplo, la cifra de Finanzas ya viene unificada por cliente. Con la opción B, el CRM da 231.500 − 12.600 = 218.900: quita los clientes sin compras, pero no los duplicados.
>
> Se usa en la página: https://aaramirez.github.io/ciclo-de-vida-del-dato/12-metadatos-catalogo-linaje.html#12-lab-2

El diccionario de datos baja la definición a los campos. De `clientes-ejemplo.csv`, la columna `estado` tiene dos valores («activo» e «inactivo») y la regla de calidad del [capítulo 9](https://aaramirez.github.io/ciclo-de-vida-del-dato/09-calidad-del-dato.html) que verifica que un cliente activo haya comprado en el último año. El diccionario es quien conecta el campo con el término: **«`estado` = activo»** en el CRM no es lo mismo que **«cliente activo» del glosario**.

### Práctica (en la terminal): Genera el borrador del diccionario de datos de clientes

*Esta sección tiene código; si no programas, lee el primer párrafo de la práctica y salta al laboratorio.* La herramienta del proyecto lee la tabla de clientes, infiere de qué tipo es cada columna y escribe un borrador de diccionario en `salida/diccionario-clientes-ejemplo.csv`. Desde la carpeta de `cvd-ejemplo`:

```
# Windows (PowerShell)
python -m cvd diccionario clientes-ejemplo.csv

# macOS y Linux
python3 -m cvd diccionario clientes-ejemplo.csv
```

La salida es esta tabla (se recortan las columnas de ejemplos largos):

```
columna         tipo       vacíos  distintos
--------------  ---------  ------  ---------
id_registro     texto      0,0 %   200
sistema         categoría  0,0 %   4
nombre          texto      0,0 %   187
numero_fiscal   número     6,5 %   157
correo          texto      6,0 %   157
telefono        texto      4,0 %   158
contacto        texto      0,0 %   12
direccion       texto      0,0 %   159
ciudad          categoría  0,0 %   6
region          categoría  0,0 %   7
segmento        categoría  0,0 %   5
fecha_alta      fecha      0,0 %   156
ultima_compra   fecha      0,0 %   139
estado          categoría  0,0 %   2
limite_credito  número     0,0 %   14
actualizado     fecha      0,0 %   153
notas           categoría  95,5 %  5

Borrador escrito en salida\diccionario-clientes-ejemplo.csv
Completa a mano: definicion_de_negocio, dueno, sensibilidad y regla_de_calidad.
```

El archivo `salida/diccionario-clientes-ejemplo.csv` se abre con una hoja de cálculo. Tiene nueve columnas: `columna`, `tipo_inferido`, `vacios_pct`, `distintos` y `ejemplos` vienen llenas, y `definicion_de_negocio`, `dueno`, `sensibilidad` y `regla_de_calidad` están **vacías**: las completas tú.

1. Abre el archivo y completa las cuatro columnas vacías para `estado`, `numero_fiscal`, `region` y `limite_credito`.
2. Para cada fila, anota quién te parece que debería ser el dueño y si tuviste que adivinar.
3. Busca en el archivo las columnas que no sabes describir.

**Qué observar:** la herramienta infiere `numero_fiscal` como «número», pero un número fiscal es un **identificador**: no se suma ni se promedia, y puede empezar con ceros. Por eso una persona tiene que revisar lo que infiere una máquina. La columna `region` tiene 7 valores distintos para 3 regiones (Norte, Centro, Sur más «norte», «centro», «sur» y «Nrte»), y `notas` está vacía en el 95,5 %. Lo más importante es lo que **no** pudiste llenar: casi seguro dudaste con `limite_credito` (¿quién decide el límite?, ¿Finanzas o Comercial?), con `contacto` y con `estado` (¿activo según quién?). Un campo que no puedes describir es un campo sin dueño, y un campo sin dueño es la primera tarea de Gabriela y su equipo.

## El catálogo de datos (*data catalog*): inventario, búsqueda, propietarios, clasificación y etiquetas

Un **catálogo de datos** (*data catalog*) reúne en un solo lugar la lista de los activos de datos de la empresa (tablas, vistas, informes, modelos, archivos), con sus metadatos, para que cualquier persona los encuentre y entienda sin preguntarle a nadie. Hace cinco cosas:

1. **Inventario**: se conecta a los sistemas (el ERP, *Enterprise Resource Planning*, planificación de recursos de la empresa; el CRM; el almacén de datos, *data warehouse*, la base donde se reúnen los datos de todos los sistemas para analizarlos; y las herramientas de informes) y lista lo que hay. Se actualiza solo.
2. **Búsqueda**: se encuentra por palabra («clientes activos»), por área o por dueño, como en un buscador.
3. **Propietarios**: cada activo muestra quién es su dueño y su *steward*; las preguntas llegan a esa persona y no al área de tecnología.
4. **Clasificación y etiquetas** (*tags*): marcas como «contiene datos personales», «Confidencial», «cifras oficiales». La clasificación en cuatro niveles (Público, Interno, Confidencial y Secreto) se explica en el [capítulo 13](https://aaramirez.github.io/ciclo-de-vida-del-dato/13-seguridad-y-cumplimiento.html), y el catálogo es el lugar donde se ve.
5. **Confianza**: junto a cada tabla muestra su calidad (el resultado de las reglas), cuándo se actualizó y qué informes la usan.

Un catálogo sin dueños ni definiciones es un inventario caro: tiene todas las tablas y ninguna respuesta. El capítulo [14](https://aaramirez.github.io/ciclo-de-vida-del-dato/14-arquitecturas-y-ciclo-de-vida.html) vuelve sobre eso con el «pantano de datos».

*Diagrama: **Glosario, diccionario y catálogo.** Tres bandas, una sobre otra. Arriba, el glosario de negocio responde «qué significa»: el término cliente activo, con su definición, su dueña y su *steward*. En medio, el diccionario de datos responde «qué contiene»: el campo `estado`, su tipo y sus valores, su sensibilidad y su regla de calidad. Abajo, el catálogo de datos responde «dónde está y quién lo cuida»: la vista `dw.v_clientes_activos` con su dueño, sus etiquetas, su clasificación, su linaje y su calidad. Flechas punteadas entre las bandas dicen que el catálogo enlaza las otras dos.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/12-metadatos-catalogo-linaje.html#12-diagrama-3))

> **En la práctica.** Los catálogos son una categoría de producto muy poblada. **DataHub** y **OpenMetadata** son proyectos de código abierto, con demostraciones públicas y mucha documentación. **Collibra**, **Alation**, **Atlan**, **Microsoft Purview** y **Unity Catalog** (de Databricks) son ejemplos comerciales o de plataforma. Casi todos hacen lo mismo: conectores que leen metadatos técnicos, una capa donde se escriben los de negocio y un buscador. La diferencia está en cuántos sistemas conectan, cuánto cuestan y cuánto trabajo piden. El capítulo [16](https://aaramirez.github.io/ciclo-de-vida-del-dato/16-tecnologia-del-gobierno.html) los compara con criterios de elección.

### Práctica (en el navegador): Explora la demostración pública de DataHub

Abre [demo.datahub.com](https://demo.datahub.com): es una instalación pública de DataHub con datos de ejemplo, sin registro, a la que entras como invitado (la página te saluda como «Demo Guest»). No instales nada, no cambies nada: solo mira. A diciembre de 2026 se veía así, aunque el contenido de una demo puede cambiar.

1. En la portada, mira las tarjetas de **Domains** (dominios), **Platforms** (plataformas) y la caja de búsqueda.
2. Escribe `customers` en la búsqueda y filtra por **Datasets** (conjuntos de datos). Verás tablas de plataformas como dbt, BigQuery o PostgreSQL. Abre una que se llame `customers`.
3. Mira la página del activo: sus columnas, la documentación (**Documentation**), el linaje (**Lineage**) y, en el resumen, quién es el dueño (**Owners**), el dominio (**Domain**), las etiquetas (**Tags**) y los términos del glosario (**Terms**).
4. Abre el linaje (**Lineage**). Si la tabla que elegiste no lo muestra, vuelve a la búsqueda y abre otra: no todas las tablas de una demo tienen linaje.
5. Busca en el menú la sección **Glossary** (glosario) y mira cómo se organizan los términos.

**Qué observar:** qué metadatos tiene la tabla (columnas con su tipo y, si las hay, descripciones), quién figura como dueño (en una demo es frecuente que no tenga ninguno: «No owners yet»), qué columnas dependen de otras en la pestaña de linaje y cuántos activos están «aguas arriba» (la tabla `customers` de ejemplo depende de varias tablas fuente). Compara con el catálogo de Alimentos Ejemplo: en tu empresa, cada una de esas páginas tendría en el campo «dueño» un nombre y en «términos» la definición aprobada de «cliente activo». Lo que ves vacío en la demo es justamente lo que el gobierno del dato tiene que llenar.

## Linaje (*data lineage*): de punta a punta, a nivel de tabla y de columna, y para qué sirve

El **linaje** (*data lineage*) es el mapa del recorrido de un dato: de qué sistemas nace, por qué cargas y transformaciones pasa y dónde se consume. Responde una pregunta que parece sencilla y casi nunca lo es: «¿de dónde sale este número?».

El de «clientes activos» de Alimentos Ejemplo es este. Dos sistemas de origen, `erp.facturas` (del ERP) y `crm.cuentas`, se cargan **cada noche a las 02:00** al almacén de datos: se llenan las tablas `dw.dim_cliente` y `dw.fact_ventas`. Sobre ellas hay una **vista** (*view*, una consulta guardada que se comporta como una tabla), `dw.v_clientes_activos`, que aplica la definición del comité. La vista tiene tres consumidores: la tarjeta «Clientes activos» del tablero «Ventas · noviembre 2026», el informe «Cierre mensual de Finanzas» y el modelo «Riesgo de abandono» del equipo de analítica.

*Diagrama: **El linaje de clientes activos, a nivel de tabla.** De izquierda a derecha, cinco columnas: los orígenes `erp.facturas` y `crm.cuentas`; la carga nocturna de las 02:00; las tablas `dw.dim_cliente` y `dw.fact_ventas` del almacén; la vista `dw.v_clientes_activos`; y los tres consumidores (tarjeta del tablero, informe de Finanzas y modelo de abandono). Debajo, dos flechas largas: «hacia atrás» (de dónde sale el número) y «hacia adelante» (qué se rompe si algo cambia).* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/12-metadatos-catalogo-linaje.html#12-diagrama-4))

Hay dos niveles de detalle:

- **A nivel de tabla** (*table-level lineage*): dice que `dw.v_clientes_activos` depende de `dw.dim_cliente` y de `dw.fact_ventas`. Es lo que se ve en la figura.
- **A nivel de columna** (*column-level lineage*): dice qué columna alimenta a cuál. La columna `estado` de `crm.cuentas` llega a `dw.v_clientes_activos.activo` y de ahí a la tarjeta y al modelo, pero no al informe. Cuesta más de obtener y vale mucho más.

*Diagrama: **El linaje a nivel de columna.** Dos caminos: la columna `estado` de `crm.cuentas` pasa a `dim_cliente.estado` y a `v_clientes_activos.activo` y llega a la tarjeta y al modelo de abandono; la columna `fecha_factura` de `erp.facturas` pasa a `fact_ventas.fecha` y a `v_clientes_activos.ultima_factura` y llega a los tres consumidores. Una nota dice que el linaje de columna dice qué consumidor se rompe si se cambia o se renombra esa columna, y que el de tabla solo dice que algo depende de la tabla.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/12-metadatos-catalogo-linaje.html#12-diagrama-5))

El linaje sirve para tres cosas, y las tres son de negocio, no de técnica:

1. **Análisis de impacto** (*impact analysis*, hacia adelante): antes de cambiar o apagar algo, saber qué se rompe. Si Ricardo Sandoval, el custodio de los sistemas, va a renombrar `estado` en el CRM, el linaje le dice qué dos consumidores se verían afectados y a quién avisar.
2. **Auditoría y explicación** (hacia atrás): contestarle a un auditor o a Valeria de dónde sale una cifra, y por qué transformaciones pasó. El linaje es la forma moderna de la «trazabilidad».
3. **Confianza**: un número cuyo origen se puede seguir, y se sabe quién es su dueño, se cree más. Es también la base para decidir qué datos son aptos para un modelo de IA (inteligencia artificial, *artificial intelligence*: un programa que aprende patrones de los datos), tema del [capítulo 15](https://aaramirez.github.io/ciclo-de-vida-del-dato/15-datos-para-ia.html).

El linaje se obtiene de tres maneras: **leyendo las consultas** (analizando el SQL, *Structured Query Language*, el lenguaje de consulta de datos, de las cargas y las vistas, lo que hacen los catálogos), **recibiendo eventos** de los programas que mueven los datos (lo que describe el estándar de la sección siguiente) o **dibujándolo a mano**, lo que sirve para empezar pero se desactualiza en semanas. El recorrido técnico de las cargas está en el curso de [«Ingeniería de datos»](https://aaramirez.github.io/ingenieria-de-datos/).

> **Laboratorio interactivo: El viaje de un número**
>
> Toca la tarjeta «Clientes activos» y sigue su linaje hacia atrás: verás en azul todo lo que le da origen. Después toca la vista y mira, hacia adelante, qué depende de ella. Con el selector, elige una columna de origen (por ejemplo la fecha de la factura o el estado de la cuenta) y mira qué consumidores se romperían si la cambias.
>
> Es el linaje de «clientes activos» de Alimentos Ejemplo (datos sintéticos): `erp.facturas` y `crm.cuentas` pasan por la carga nocturna de las 02:00 al almacén de datos, la vista `dw.v_clientes_activos` y tres consumidores. Toca cualquier recuadro. Con una columna elegida, se ilumina solo el camino que ella recorre y los consumidores que se verían afectados.
>
> Se usa en la página: https://aaramirez.github.io/ciclo-de-vida-del-dato/12-metadatos-catalogo-linaje.html#12-lab-1

## Estándares abiertos: OpenLineage para el linaje, DCAT y PROV del W3C, y los principios FAIR

Cada herramienta de datos describe el linaje y los metadatos a su manera, y por eso conectar un orquestador con un catálogo pedía un trabajo a la medida. Los **estándares abiertos** quitan ese problema: si los dos lados hablan el mismo idioma, se conectan sin traducir. Cuatro valen la pena conocer.

**OpenLineage** es un estándar abierto, con una especificación pública, para capturar el linaje **mientras ocurre**. Su modelo tiene tres piezas: un **trabajo** (*job*, por ejemplo la carga de las 02:00), una **ejecución** (*run*, esta vez en particular) y los **conjuntos de datos** (*datasets*) que esa ejecución lee y escribe. Cada ejecución emite **eventos** (inicio, fin, falla) que un catálogo recibe y convierte en el mapa de linaje. Se pueden agregar detalles opcionales (*facets*), como el esquema o las estadísticas. La especificación vigente está en la documentación de OpenLineage; a diciembre de 2026 es la 1.56.0.

**DCAT** (*Data Catalog Vocabulary*, vocabulario de catálogos de datos) es un estándar del **W3C** (el consorcio que define los estándares de la web) para describir catálogos: un catálogo contiene **conjuntos de datos**, y cada uno tiene **distribuciones** (formas de obtenerlo, como un archivo CSV, *comma-separated values*, valores separados por comas, o una interfaz de consulta). Su versión 3 es Recomendación del W3C desde agosto de 2024. Lo usan mucho los portales de datos abiertos de gobiernos.

**PROV** es la familia de estándares del W3C (2013) sobre **procedencia** (*provenance*): quién hizo qué con qué. Describe **entidades** (el informe), **actividades** (la carga) y **agentes** (la persona o el sistema responsable), y las relaciones entre ellas: «el informe fue generado por la carga y atribuido a la *steward*». Sirve para auditar y para reconstruir una cadena de decisiones.

Los **principios FAIR** (2016) son una guía para que los datos se puedan reutilizar: **F**indable (encontrables, con identificadores y metadatos ricos), **A**ccessible (accesibles, con una forma clara de pedirlos y quién puede), **I**nteroperable (interoperables, con vocabularios compartidos) y **R**eusable (reutilizables, con licencia y procedencia). Nacieron en la investigación científica, y hoy se usan como lista de verificación para cualquier catálogo.

*Diagrama: **Cuatro estándares abiertos de metadatos.** Cuatro paneles. OpenLineage: un trabajo (la carga de las 02:00) que lee conjuntos de datos de entrada y escribe de salida, y cada ejecución emite eventos de inicio, fin o falla. DCAT: un catálogo que contiene un conjunto de datos (clientes activos) con su distribución (un archivo CSV o una interfaz de consulta). PROV: una entidad (el informe) generada por una actividad (la carga) y atribuida a un agente (la *steward*). FAIR: cuatro casillas con las letras F, A, I y R y sus nombres en español e inglés.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/12-metadatos-catalogo-linaje.html#12-diagrama-6))

No hay que adoptarlos todos desde el primer día. Para Alimentos Ejemplo, el orden razonable es: primero los **principios FAIR**, como lista de verificación del catálogo; después **OpenLineage**, cuando haya cargas automatizadas que emitan eventos; y DCAT y PROV cuando haya que compartir un catálogo con un tercero o un regulador.

## Metadatos activos y catálogos con IA: descripciones generadas, búsqueda en lenguaje natural y su control

Hasta aquí, los metadatos son **pasivos**: se escriben y se leen. Los **metadatos activos** (*active metadata*) son los que además **disparan acciones**: una tabla cuya última carga falló se marca como «no confiable» en el catálogo y se avisa a sus consumidores; una columna etiquetada como dato personal activa una regla de acceso; una tabla sin consultas en 12 meses se propone para archivo (el calendario de retención es del [capítulo 5](https://aaramirez.github.io/ciclo-de-vida-del-dato/05-archivo-retencion-eliminacion.html)). El catálogo deja de ser un mapa y pasa a ser un tablero de control.

La IA se está usando en los catálogos para tres cosas:

- **Descripciones generadas** (*AI-generated descriptions*): un modelo lee los nombres de las columnas, algunos valores y las consultas, y propone «`estado`: situación del cliente en el CRM, con valores activo o inactivo». Ahorra semanas de escritura.
- **Búsqueda en lenguaje natural** (*natural-language search*): en vez de adivinar el nombre de una tabla, se escribe «¿dónde están las ventas por región del último mes?» y el catálogo propone activos.
- **Sugerencias de etiquetas y de clasificación**: el modelo propone qué columnas parecen datos personales.

Tienen un riesgo común, el mismo de cualquier automatización: **suenan seguras aunque se equivoquen**. Una descripción generada para `estado` puede decir «cliente activo», mezclando el campo con el término del glosario, justo la confusión que este capítulo cierra. Por eso hay cuatro controles que conviene exigir:

1. **Una persona revisa antes de publicar.** Lo generado queda como «sugerencia» hasta que el *steward* lo acepta.
2. **Se marca lo que es generado**, para que el lector sepa qué fue escrito por una persona y qué por una máquina.
3. **Se sabe qué datos ve el modelo**: si se envían nombres de columnas y valores de ejemplo a un servicio externo, pueden incluirse datos personales. Esto se cuida en el [capítulo 13](https://aaramirez.github.io/ciclo-de-vida-del-dato/13-seguridad-y-cumplimiento.html) y en el curso de [«Protección de datos»](https://aaramirez.github.io/proteccion-de-datos/).
4. **El resultado se mide**: cuántas sugerencias se aceptan, se corrigen o se rechazan.

El capítulo [16](https://aaramirez.github.io/ciclo-de-vida-del-dato/16-tecnologia-del-gobierno.html) incluye un laboratorio de «un día del *steward*» con exactamente este problema: aceptar o rechazar veinte sugerencias de una IA.

## Para cerrar: el caso de las dos cifras

El comité del mes siguiente aprueba tres cosas. Primero, la definición de «cliente activo» que cierra la discusión, con Marcela Bustos como dueña y Diana Cuevas como *steward*. Segundo, que la tarjeta «Clientes activos» del tablero de Tomás muestre un enlace al glosario. Tercero, que cualquier cambio en `crm.cuentas` o en `erp.facturas` pase por el linaje antes de ejecutarse, para avisar a los tres consumidores. Con esas tres decisiones, el problema que abrió el curso queda resuelto, y la semilla de la siguiente etapa también: el [capítulo 13](https://aaramirez.github.io/ciclo-de-vida-del-dato/13-seguridad-y-cumplimiento.html) clasifica los datos según su sensibilidad, para que el catálogo diga no solo qué significa un dato sino cómo se protege.

La idea clave: **Un número sin definición ni linaje es una opinión: el catálogo y el linaje son lo que permite confiar en él.**

### Pruébate

- **Finanzas dice 200.000 clientes activos y Comercial 231.500. ¿Cuál se equivocó?**
  Respuesta: Ninguna. Usaron la misma palabra con definiciones distintas: Finanzas cuenta clientes con una factura en 12 meses; Comercial, cuentas con estado «activo» en el CRM, que incluye 18.900 registros duplicados y 12.600 clientes sin compras hace más de un año.
- **¿Qué diferencia hay entre un glosario de negocio y un diccionario de datos?**
  Respuesta: El glosario define términos del negocio en palabras de la empresa (cliente activo); el diccionario describe los campos de una tabla (nombre, tipo, valores, sensibilidad, regla de calidad) y los enlaza con el término correspondiente.
- **¿Por qué un catálogo conectado a una base de datos todavía no sabe qué significa la columna `estado`?**
  Respuesta: Porque los metadatos técnicos (nombres, tipos) se extraen solos, pero el significado de negocio, el dueño y la definición los escribe una persona.
- **Ricardo va a renombrar la columna `estado` de `crm.cuentas`. ¿Qué linaje consulta y qué descubre?**
  Respuesta: El linaje hacia adelante, mejor a nivel de columna: muestra que `estado` llega a la tarjeta «Clientes activos» y al modelo «Riesgo de abandono», pero no al informe «Cierre mensual de Finanzas». Hay que avisar a esos dos.
- **¿Para qué sirve un estándar como OpenLineage?**
  Respuesta: Para que los programas que mueven datos informen su linaje en un formato común (trabajo, ejecución y conjuntos de datos), y cualquier catálogo lo entienda sin una conexión hecha a la medida.
- **Un catálogo con IA propone la descripción «cliente activo» para la columna `estado`. ¿Qué haces?**
  Respuesta: No la publicas sin revisar: confunde el campo del CRM con el término del glosario, que tiene otra definición. La revisión humana corrige la descripción y la marca como validada.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **gráfico acíclico dirigido** (*DAG*, *directed acyclic graph*) y por qué describe bien el linaje de los datos?
   Pista: busca «DAG directed acyclic graph explicado».
2. ¿Qué diferencia hay entre una **taxonomía** y una **ontología** y cuál usa un glosario de negocio?
   Pista: busca «taxonomía vs ontología glosario».
3. ¿Qué es un **identificador persistente** (por ejemplo un DOI, *Digital Object Identifier*, identificador digital de objeto) y por qué lo piden los principios FAIR?
   Pista: busca «persistent identifier DOI FAIR».
4. ¿Qué es un **analizador sintáctico** (*parser*) y cómo lee una consulta SQL para sacar de ella qué tablas y columnas usa?
   Pista: busca «SQL parser column lineage».
5. ¿Qué es una **vista materializada** y en qué se diferencia de una vista normal?
   Pista: busca «materialized view vs view».

### Para saber más

- [OpenLineage: el modelo de objetos (inglés)](https://openlineage.io/docs/spec/object-model) · referencia
- [DCAT versión 3, recomendación del W3C (inglés)](https://www.w3.org/TR/vocab-dcat-3/) · referencia
- [PROV: visión general de la familia de documentos, W3C (inglés)](https://www.w3.org/TR/prov-overview/) · referencia
- [Los principios FAIR, GO FAIR (inglés)](https://www.go-fair.org/fair-principles/) · lectura
- [OpenMetadata: linaje de datos (inglés)](https://docs.open-metadata.org/latest/how-to-guides/data-lineage) · referencia
