---
titulo: "Herramientas de catálogo, calidad y linaje, y el gobierno con IA"
curso: "Ciclo de vida y gobierno del dato: de la captura a la eliminación"
posicion: "Capítulo 16 de 16"
url: https://aaramirez.github.io/ciclo-de-vida-del-dato/16-tecnologia-del-gobierno.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Herramientas de catálogo, calidad y linaje, y el gobierno con IA

*Gabriela Ferreyra ya tiene dueños, reglas, un glosario y un tablero de calidad, pero todo vive en hojas de cálculo y en la cabeza de tres personas. Este capítulo recorre las familias de herramientas con que las empresas gobiernan el dato (catálogo, calidad, linaje, datos maestros, privacidad y observabilidad), da criterios para elegir, muestra cómo la inteligencia artificial está cambiando el trabajo de los data stewards y explica cómo gobernar a los propios agentes de IA.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ciclo-de-vida-del-dato/16-tecnologia-del-gobierno.html.

Seis meses después de empezar, **Gabriela Ferreyra** tiene un comité que se reúne una vez al mes, cinco dueños de dominio, un glosario con la definición de «cliente activo» y un tablero de calidad con semáforo. Y tiene un problema de escala: el glosario es una hoja de cálculo, el inventario de datos es otra, las reglas de calidad se corren a mano con un script y el linaje de «clientes activos» está dibujado en una presentación. **Diana Cuevas**, la *data steward* de cliente y proveedor, pasa media semana poniendo al día esas hojas. Gabriela pregunta lo que pregunta cualquiera en su lugar: «¿con qué herramienta se hace esto?».

Una advertencia antes de empezar. **Las herramientas de este capítulo son ejemplos públicos del mercado, no recomendaciones**, y este mercado cambia rápido: a diciembre de 2026, por ejemplo, Informatica pertenece a Salesforce desde noviembre de 2025 y Reltio pertenece a SAP (la empresa alemana de software de gestión) desde mayo de 2026. Lo que cada producto hace hoy lo dice su documentación vigente, enlazada al final. Y una advertencia más importante: **ninguna herramienta gobierna el dato por sí sola**. Lo que sigue es el mapa para que Gabriela sepa qué comprar, qué construir y qué no necesita todavía.

## Qué cubre cada familia: catálogo, calidad, linaje, MDM, privacidad y observabilidad

Imagina una biblioteca grande. Para que funcione hace falta un **fichero** que diga qué libros hay y de quién son, un **control de calidad** que revise que no falten páginas, un **registro de préstamos** que diga por qué manos pasó cada libro, un **bibliotecario** que decida cuál de las diez ediciones es la oficial, un **sistema de acceso** que decida quién entra a la sala reservada y un **guardia** que avise si algo desapareció esta mañana. Las seis familias de herramientas de gobierno del dato son esas seis funciones.

> **Imagínalo así.** La biblioteca. El **catálogo** es el fichero; la **calidad**, el control de páginas; el **linaje**, el registro de préstamos; los **datos maestros** (*master data management*, MDM), el bibliotecario que fija la edición oficial; la **privacidad**, el acceso a la sala reservada; y la **observabilidad de datos** (*data observability*), el guardia que avisa de lo raro. Una biblioteca puede funcionar con tres de las seis; ninguna funciona sin saber quién es el dueño de cada estante.

- **Catálogo de datos** (*data catalog*): el inventario con búsqueda de lo que hay, con su descripción, su dueño, su clasificación y sus etiquetas (el capítulo [12](https://aaramirez.github.io/ciclo-de-vida-del-dato/12-metadatos-catalogo-linaje.html) explica el concepto). Es la familia central, y muchas otras se enchufan en ella.
- **Calidad del dato**: corre las reglas de calidad (el capítulo [10](https://aaramirez.github.io/ciclo-de-vida-del-dato/10-medir-la-calidad.html) mide, aquí se automatiza) y guarda el resultado.
- **Linaje** (*data lineage*): sigue un dato de punta a punta, automáticamente, a partir de lo que dicen los sistemas que lo mueven.
- **Datos maestros** (MDM): unifica a los clientes, los proveedores y los productos en un registro de oro (capítulo [11](https://aaramirez.github.io/ciclo-de-vida-del-dato/11-datos-maestros.html)).
- **Privacidad**: detecta y etiqueta datos personales y aplica las políticas de acceso y retención del capítulo [13](https://aaramirez.github.io/ciclo-de-vida-del-dato/13-seguridad-y-cumplimiento.html). Suele venir dentro del catálogo o de la plataforma de la nube.
- **Observabilidad de datos**: vigila las tablas en producción (cuándo se actualizaron, si cambió el volumen, si la distribución se movió) y avisa sin que alguien haya escrito una regla para ese caso.

*Diagrama: **Las seis familias de herramientas.** Una cuadrícula de seis recuadros (catálogo, calidad, linaje, MDM, privacidad y observabilidad). Cada uno dice la pregunta que responde y trae ejemplos públicos del mercado a diciembre de 2026. El catálogo está resaltado porque es la familia a la que se conectan las demás.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/16-tecnologia-del-gobierno.html#16-diagrama-1))

Una idea que ahorra dinero: **muchas funciones se solapan**. Un catálogo comercial trae calidad y linaje; una herramienta de calidad se integra con el catálogo; la plataforma de la nube trae su propio catálogo. Por eso la pregunta útil no es «¿qué familia compro?» sino «¿qué dolor tengo hoy?». Para Alimentos Ejemplo, el dolor de hoy son dos cifras de clientes activos (catálogo con glosario y linaje) y un proveedor dado de alta cuatro veces (calidad y, después, MDM).

## Catálogos y gobierno: DataHub y OpenMetadata (código abierto), y Collibra, Alation, Atlan, Microsoft Purview y Unity Catalog como ejemplos del mercado

Un catálogo moderno **no copia los datos**. Un **conector** (*connector*) lee de cada sistema (el ERP, *Enterprise Resource Planning*, el sistema de gestión; el CRM, *Customer Relationship Management*, el de clientes; el almacén y el tablero) sus **metadatos**: nombres de tablas y columnas, tipos, y qué consulta alimenta qué tabla. Los lleva al catálogo, que los guarda y deja que las personas agreguen lo que ningún sistema sabe: la descripción en lenguaje de negocio, el dueño, la clasificación y las etiquetas.

*Diagrama: **Cómo trabaja un catálogo.** Cuatro fuentes a la izquierda (ERP, CRM, almacén de datos, tablero) pasan por un conector que lee los metadatos y no los datos. Los metadatos llegan al catálogo, que guarda tablas, descripciones, dueños, etiquetas, linaje y calidad. A quienes lo usan: quien busca un dato, el *data steward* que lo documenta y quien revisa el linaje antes de cambiar un campo.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/16-tecnologia-del-gobierno.html#16-diagrama-2))

Ejemplos públicos del mercado, en dos grupos:

- **Código abierto**: **DataHub** nació en LinkedIn, se liberó en 2020 y hoy es un proyecto de la comunidad con licencia Apache 2.0; su demostración pública está en `demo.datahub.com`. **OpenMetadata** es otro catálogo de código abierto, con su documentación en `docs.open-metadata.org`. Los dos se instalan y se mantienen por cuenta propia, o se contratan como servicio: DataHub tiene una versión alojada (*DataHub Cloud*), y varias funciones de automatización aparecen en la documentación como parte de esa versión.
- **Plataformas comerciales y de la nube**: **Collibra**, **Alation** y **Atlan** son plataformas comerciales de catálogo y gobierno. **Microsoft Purview** es la oferta de Microsoft, integrada con su nube. **Unity Catalog** es el catálogo de Databricks; existe además una versión de código abierto (Apache 2.0) alojada en la LF AI & Data Foundation (la fundación de la Linux Foundation para proyectos abiertos de inteligencia artificial, IA (*artificial intelligence*), y datos).

Qué se espera de un catálogo, sea cual sea: conectores para las fuentes de la empresa, búsqueda, glosario de negocio, dueño y *steward* por activo, etiquetas de clasificación (Público, Interno, Confidencial, Secreto), linaje y un lugar donde se vean los resultados de calidad. La diferencia entre productos está en cuántas fuentes cubren de fábrica, cuánto se automatiza y cuánto cuesta mantenerlos.

## Calidad y pruebas de datos: Great Expectations, Soda, las pruebas de dbt y las plataformas de observabilidad

El capítulo 10 midió la calidad con un tablero. En producción, la calidad se mide **cada vez que llegan datos nuevos**, y se escribe como código junto al proceso que los mueve: una **prueba de datos** (*data test*) o **expectativa** (*expectation*) es una frase como «el número fiscal es único» o «ningún límite de crédito supera el millón» que se ejecuta sola en cada carga.

- **Great Expectations** (la biblioteca de código abierto se llama GX Core) permite escribir expectativas en Python y correrlas sobre una tabla.
- **Soda** permite escribir las verificaciones en un lenguaje sencillo de reglas (SodaCL) y se conecta a muchos almacenes.
- **Las pruebas de dbt** (*dbt tests*) se declaran junto al modelo de datos de dbt, la herramienta con que muchos equipos transforman tablas dentro del almacén; las más comunes son «no nulo», «único», «valores aceptados» y «relación entre tablas».
- **Plataformas de observabilidad**, como Monte Carlo, vigilan las tablas sin que alguien escriba la regla, y suman reglas propias.

*Diagrama: **Calidad como código en la carga nocturna.** A las 02:00 la carga mueve datos del ERP y el CRM. Antes de publicar, una prueba verifica que `numero_fiscal` sea único. Si pasa, se publica y se actualiza el tablero. Si falla, se detiene, se avisa al *steward* y el resultado se guarda en el catálogo. Un evento de OpenLineage deja anotado qué corrió.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/16-tecnologia-del-gobierno.html#16-diagrama-3))

La ventaja frente al tablero del capítulo 10 es doble: la regla vive junto al código (si alguien cambia la carga, ve la regla) y la falla **frena** el dato malo antes de que llegue al tablero de Tomás. El costo es que alguien debe mantener las reglas: una prueba de datos sin dueño se apaga a la primera falla molesta, y ese es un problema de gobierno, no de herramienta.

Si programas, la práctica de Great Expectations del capítulo 10 es la mejor forma de ver esto. Si no programas, quédate con la idea: **una regla de calidad deja de ser un documento y pasa a ser un guardia**.

## Linaje abierto: OpenLineage y su conexión con orquestadores y motores de consulta

El linaje que se dibuja a mano se desactualiza el mismo mes. El linaje útil se **captura solo**, cuando el trabajo corre. **OpenLineage** es un estándar abierto para eso: define un formato común con el que los motores y los orquestadores (los programas que ordenan y lanzan las cargas) informan «este trabajo leyó estas tablas y escribió estas otras». Es un proyecto de la LF AI & Data Foundation y su documentación dice que se integra con Apache Airflow (orquestador que programa y lanza las cargas), Apache Spark y Apache Flink (motores que procesan datos en lotes y en flujo continuo), dbt, Great Expectations y Trino (motor que consulta tablas de varias fuentes con SQL), entre otros. El recorrido técnico de esas cargas, que es de «Ingeniería de datos», se ve en [ese curso](https://aaramirez.github.io/ingenieria-de-datos/).

Para Gabriela significa que el linaje de `dw.v_clientes_activos` (desde `erp.facturas` y `crm.cuentas`, por la carga de las 02:00, hasta los tres consumidores) puede salir del trabajo mismo. Un catálogo que entiende OpenLineage lo muestra sin que Diana lo dibuje. Dos límites: solo se ve lo que está instrumentado (la hoja de cálculo paralela `clientes_vip_final_v3.xlsx` no aparece), y el linaje de **columnas** es más difícil que el de tablas.

## MDM: Informatica, Reltio, Profisee, Stibo y SAP MDG como ejemplos

Los productos de **datos maestros** implementan lo del capítulo 11: coincidencia y fusión de duplicados, registro de oro con reglas de supervivencia, flujos de aprobación y distribución del dato maestro a los demás sistemas. Los ejemplos públicos del mercado: **Informatica** (hoy parte de Salesforce), **Reltio** (parte de SAP desde mayo de 2026), **Profisee**, **Stibo Systems** y **SAP Master Data Governance** (*MDG*, gobierno de datos maestros, para quien trabaja sobre el ERP de SAP).

Dos observaciones prácticas. Primera, son los productos más caros y de implantación más larga de este capítulo, porque obligan a decidir las reglas de supervivencia y los flujos de aprobación con los dueños de dominio. Segunda, muchas empresas **empiezan sin ellos**: un ERP o un CRM con una regla de «buscar antes de crear», más una limpieza periódica con scripts como el `duplicados` del curso, resuelven buena parte del problema de los 18.900 duplicados. El MDM se justifica cuando hay varios sistemas que crean al mismo cliente y nadie decide cuál manda.

## Criterios de elección: cobertura de fuentes, integración, costo, adopción y dependencia del proveedor

Con el mapa en la mano, Gabriela necesita decidir. Cinco criterios sirven para casi cualquier compra de herramientas de datos:

1. **Cobertura de fuentes**: ¿lee los sistemas que la empresa **realmente** tiene, o solo los de la lista de moda? Se pide una prueba con el ERP y el CRM propios.
2. **Integración**: ¿se conecta con el almacén, los orquestadores y el catálogo? Una herramienta aislada crea otra hoja de cálculo.
3. **Costo**: licencia, nube y, sobre todo, **las horas de quien la mantiene**. Una herramienta de código abierto sin licencia puede costar más en horas que una comercial.
4. **Adopción**: ¿la van a usar los dueños y los *stewards*? Una herramienta que solo entiende el equipo de tecnología fracasa.
5. **Dependencia del proveedor** (*vendor lock-in*): ¿se pueden sacar los metadatos y los glosarios, y cambiar de herramienta? Se pregunta antes de firmar.

*Diagrama: **Cinco criterios para elegir.** Cinco franjas, una por criterio, cada una con la pregunta que hay que hacer: cobertura de fuentes, integración, costo, adopción y dependencia del proveedor. Abajo: los criterios se ponderan según lo que importa a la empresa, y el resultado cambia con los pesos.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/16-tecnologia-del-gobierno.html#16-diagrama-4))

Elegir bien es ponderar, no sumar. Una empresa con tres personas en la oficina de gobierno pesa más el costo y la adopción; una empresa con cientos de fuentes pesa más la cobertura. El laboratorio te deja mover los pesos y ver cómo se reordenan las familias para Alimentos Ejemplo.

> **Laboratorio interactivo: Matriz de decisión**
>
> Pon un peso de 0 a 5 a cada criterio (cobertura de fuentes, integración, costo, adopción y poca dependencia del proveedor), o elige uno de los tres perfiles de ejemplo, y mira cómo se reordenan cinco familias de herramientas para Alimentos Ejemplo, con sus puntajes de 1 a 5. La lectura dice cuál gana y qué criterio pesa más. Los puntajes son de la ilustración, no una evaluación de productos.
>
> Se usa en la página: https://aaramirez.github.io/ciclo-de-vida-del-dato/16-tecnologia-del-gobierno.html#16-lab-1

Un consejo que sale del laboratorio: si dos familias quedan casi empatadas, **el desempate no es técnico**. Se hace un piloto pequeño, por ejemplo catalogar las 17 columnas de la tabla de clientes de ejemplo y correr diez reglas de calidad, y se mide cuánto trabajo manual queda. La próxima práctica sirve para eso.

### Práctica (en el navegador): Mira cómo registra una regla de calidad un catálogo de código abierto

No necesitas registrarte ni instalar nada. Abre la demostración pública de DataHub, [https://demo.datahub.com](https://demo.datahub.com), o la documentación de OpenMetadata sobre pruebas de calidad, [https://docs.open-metadata.org/latest/how-to-guides/data-quality-observability/quality](https://docs.open-metadata.org/latest/how-to-guides/data-quality-observability/quality). En las dos solo mira: no cambies nada.

1. En la demostración de DataHub, busca un conjunto de datos (una tabla) y ábrelo. Mira su descripción, su dueño y sus etiquetas.
2. Busca en su pantalla dónde se muestra la calidad o las verificaciones de ese conjunto y el linaje. Si no están en la demostración, lee la página de DataHub sobre *assertions* ([https://docs.datahub.com/docs/managed-datahub/observe/assertions](https://docs.datahub.com/docs/managed-datahub/observe/assertions)) y anota los tipos que enumera (frescura, volumen, métrica de columna, valor de columna, consulta personalizada y esquema).
3. En la documentación de OpenMetadata, anota de qué maneras se crea una prueba de calidad (desde la interfaz, con un archivo YAML (un formato de texto de configuración) o con pruebas personalizadas) y dónde se ven los resultados.
4. Elige una regla de la tabla de clientes de ejemplo, como «el número fiscal es único», y escribe qué datos te pediría cada herramienta para registrarla: sobre qué tabla y columna, con qué parámetros y quién es su dueño.

**Qué observar:** qué metadatos pide cada herramienta antes de aceptar una regla (la tabla, la columna, el tipo de prueba y sus parámetros), dónde se ve el resultado (la ficha del conjunto, un panel de salud, una alerta) y qué parte sería manual en tu empresa: normalmente, **decidir quién es el dueño de la regla** y **qué se hace cuando falla**, que ninguna pantalla resuelve. Observa también cuáles funciones se anuncian como parte de la versión comercial y cuáles de la de código abierto: la documentación lo dice y cambia con el tiempo.

## La IA en el gobierno: documentar columnas, proponer reglas, clasificar datos personales y responder en lenguaje natural, siempre con revisión humana

Diana pasa horas escribiendo descripciones de columnas y clasificando campos. Las herramientas actuales ofrecen que una IA haga el primer borrador. Cuatro usos se repiten (el capítulo [12](https://aaramirez.github.io/ciclo-de-vida-del-dato/12-metadatos-catalogo-linaje.html) los presentó como «metadatos activos»; aquí se mira el trabajo del *steward*):

- **Documentar columnas**: la IA lee el nombre, los valores y las consultas que usan una columna y propone una descripción de negocio.
- **Proponer reglas de calidad**: mira los datos y sugiere reglas («este campo siempre es único», «este rango casi nunca se excede»).
- **Clasificar datos personales**: propone una etiqueta de clasificación o marca los campos con datos personales.
- **Responder en lenguaje natural**: «¿dónde está la facturación del mes?» y el asistente busca en el catálogo.

Todo esto ahorra tiempo, y a la vez crea un riesgo nuevo y muy humano: **aceptar sin leer**. La IA escribe con seguridad aunque se equivoque. Una descripción inventada («fecha de nacimiento del cliente» para una columna que es la fecha de alta) o una regla demasiado estrecha («el correo debe terminar en .com») entra al catálogo con el sello de «aprobado» y la siguiente persona la cree. El sesgo de confiar en lo que sugiere una máquina se llama **sesgo de automatización** (*automation bias*). Se controla con proceso, no con buenas intenciones:

- Toda sugerencia de IA se marca como tal en el catálogo («sugerido por IA, aprobado por Diana»), con quién la aprobó y cuándo.
- El *steward* ve la **evidencia** junto a la sugerencia (los valores de la columna, las reglas que ya existen), no solo la frase.
- Lo de mayor riesgo, como la clasificación de datos personales, lo revisa siempre una persona antes de cambiar un acceso.
- Se mide: cuántas sugerencias se aceptan, se editan y se rechazan. Un 100 % de aceptación no es señal de buena IA, sino de que nadie lee.

*Diagrama: **Un *data steward* con las sugerencias de una IA.** La IA propone una descripción, una regla o una clasificación. La persona revisa contra la evidencia y decide: aceptar, editar o rechazar. Lo aceptado entra al catálogo marcado como «sugerido por IA, aprobado por» una persona. Lo rechazado se registra para mejorar. Abajo: aprobar sin leer deja pasar los errores con apariencia de oficiales.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/16-tecnologia-del-gobierno.html#16-diagrama-5))

El segundo laboratorio es un día de Diana. Recibes veinte sugerencias sobre la tabla de clientes, escritas de antemano (no hay ninguna IA conectada). Cada una trae su evidencia; puedes abrirla o no. Al terminar el día verás cuáles estaban mal y cuántas dejaste pasar. Prueba una vez leyendo todo y otra con el botón «aprobar todo lo que falta sin leer».

> **Laboratorio interactivo: Un día del steward**
>
> Acepta o rechaza veinte sugerencias de una IA sobre la tabla de clientes de ejemplo (descripciones, reglas, clasificaciones y un linaje). Cada una tiene una evidencia que puedes abrir. Al terminar el día se muestran las que tenían error y cuántas dejaste pasar, con y sin leer la evidencia. Las sugerencias están escritas de antemano: no se llama a ninguna IA ni a la red.
>
> Se usa en la página: https://aaramirez.github.io/ciclo-de-vida-del-dato/16-tecnologia-del-gobierno.html#16-lab-2

> **En la práctica.** Gabriela adopta una regla de oro para el piloto del catálogo: la IA puede escribir, pero **no publica**. Todo borrador pasa por Diana o por Tomás (las cifras de ventas, dentro del dominio finanzas) y queda marcado. En la primera semana, de las sugerencias que recibe Diana, rechaza o edita una de cada tres. La cifra no la preocupa; le preocuparía que fuera cero.

## Gobernar los propios agentes de IA: qué datos pueden leer y quién lo aprueba

Un **agente de IA** (*AI agent*) es un programa que usa un modelo de lenguaje para decidir qué hacer y que llama a herramientas (consultar una tabla, leer un documento, enviar un correo) para lograrlo. El agente que consulta datos de Alimentos Ejemplo es un **usuario más de los datos**, con una diferencia: es rápido, no se cansa y hace lo que se le pidió, aunque lo pedido sea demasiado. La plataforma para construirlos y operarlos está en [«Plataforma agéntica empresarial»](https://aaramirez.github.io/plataforma-agentica-empresarial/) y cómo leen sus fuentes, en [«Aplicaciones con IA»](https://aaramirez.github.io/aplicaciones-con-ia/). Lo que le toca al gobierno del dato es lo de siempre, aplicado a un usuario nuevo:

- **Identidad**: cada agente tiene su propia cuenta, con un responsable humano, y no usa la de nadie.
- **Mínimo privilegio** (*least privilege*, el capítulo 13): lee solo lo que necesita. Un asistente de ventas lee datos Internos de ventas (dominio finanzas); no tiene por qué leer los datos de empleados.
- **Aprobación por el dueño**: cuando necesita un dato Confidencial, como los datos de clientes, lo aprueba la dueña del dominio, **Marcela Bustos**, con una fecha de vencimiento.
- **Registro**: cada lectura queda anotada, para poder auditar qué vio un agente y por qué.
- **Calidad y significado**: el agente debe leer el glosario aprobado, no cualquier definición suelta. Un agente con definiciones contradictorias de «cliente activo» da respuestas contradictorias con total aplomo.

*Diagrama: **Gobernar a un agente.** El asistente de ventas pide leer datos. Un control de permisos mira la clasificación: si es Interno y del dominio finanzas (cifras de ventas), la lectura se permite; si es Confidencial, como los clientes, hace falta la aprobación de la dueña del dominio, Marcela. Todo queda en un registro de accesos para auditar.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/16-tecnologia-del-gobierno.html#16-diagrama-6))

Y aquí vuelve el principio del capítulo: la herramienta que aplique estos permisos (el catálogo, la plataforma de la nube o la de agentes) hace cumplir lo que alguien **decidió**. Si nadie decidió qué datos puede leer un agente, la herramienta no puede inventarlo.

La idea clave: **La herramienta acelera el gobierno pero no lo reemplaza: sin dueños y sin reglas acordadas, un catálogo es solo un inventario caro.**

### Pruébate

- **¿Qué diferencia hay entre un catálogo de datos y una herramienta de calidad?**
  Respuesta: El catálogo es el inventario con descripciones, dueños y etiquetas: dice qué hay y de quién es. La herramienta de calidad corre reglas sobre los datos y dice si cumplen. Se complementan: el catálogo guarda el resultado de la calidad.
- **¿Un catálogo copia los datos de los sistemas?**
  Respuesta: No. Sus conectores leen metadatos (nombres, tipos, linaje), y las personas agregan descripciones, dueños y etiquetas. Los datos se quedan en su sistema.
- **¿Por qué se dice que una regla de calidad como código «pasa a ser un guardia»?**
  Respuesta: Porque se ejecuta sola en cada carga y puede detener la publicación de datos malos, en vez de ser un documento que alguien consulta después.
- **¿Para qué sirve OpenLineage?**
  Respuesta: Es un estándar abierto con el que los motores y orquestadores informan qué tablas leyó y escribió cada trabajo, para capturar el linaje automáticamente en vez de dibujarlo a mano.
- **Una IA sugiere para una columna la descripción «fecha de nacimiento del cliente» y es la fecha de alta. ¿Cómo se evita que entre al catálogo?**
  Respuesta: Con el proceso: la sugerencia se marca como de IA, el *steward* la revisa contra la evidencia (los valores de la columna) y solo entonces se aprueba. Aceptar sin leer es el riesgo.
- **¿Qué se le exige a un agente de IA que lee datos de la empresa?**
  Respuesta: Lo mismo que a una persona: cuenta propia con responsable, mínimo privilegio, aprobación del dueño del dominio para lo Confidencial, registro de accesos y definiciones aprobadas del glosario.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **lenguaje específico de dominio** (*domain-specific language*, DSL) y por qué herramientas como Soda lo usan para escribir reglas?
   Pista: busca «domain-specific language definición» y «SodaCL».
2. ¿Qué significa **ELT** frente a **ETL**, es decir, transformar los datos dentro del almacén o antes de cargarlos?
   Pista: busca «ELT vs ETL explicación».
3. ¿Qué diferencia hay entre procesar datos **por lotes** (*batch*) y **en flujo continuo** (*streaming*), y cuándo conviene cada uno?
   Pista: busca «batch vs streaming processing Spark Flink».
4. ¿Qué es el **Model Context Protocol** (MCP) y cómo se usa para darle a un agente acceso a herramientas y datos?
   Pista: busca «Model Context Protocol introducción».
5. ¿Qué es el **costo total de propiedad** (*total cost of ownership*) y qué incluye al comparar software de código abierto con uno comercial?
   Pista: busca «TCO open source vs commercial software».

### Para saber más

- [DataHub: documentación y proyecto (inglés)](https://docs.datahub.com/docs/introduction) · referencia
- [DataHub: demostración pública (inglés)](https://demo.datahub.com) · demostración
- [DataHub: assertions o pruebas de calidad (inglés)](https://docs.datahub.com/docs/managed-datahub/observe/assertions) · referencia
- [OpenMetadata: documentación (inglés)](https://docs.open-metadata.org/latest) · referencia
- [OpenMetadata: calidad de datos y observabilidad (inglés)](https://docs.open-metadata.org/latest/how-to-guides/data-quality-observability/quality) · referencia
- [OpenLineage: estándar abierto de linaje (inglés)](https://openlineage.io/docs/) · referencia
- [Great Expectations: documentación (inglés)](https://docs.greatexpectations.io) · referencia
- [Soda: documentación (inglés)](https://docs.soda.io) · referencia
- [dbt: pruebas de datos (inglés)](https://docs.getdbt.com/docs/build/data-tests) · referencia
- [Microsoft Purview: documentación (inglés)](https://learn.microsoft.com/en-us/purview/) · referencia
- [Unity Catalog de código abierto (inglés)](https://github.com/unitycatalog/unitycatalog) · proyecto
- [Salesforce completa la adquisición de Informatica, 18-11-2025 (inglés)](https://www.salesforce.com/news/press-releases/2025/11/18/salesforce-completes-acquisition-of-informatica/) · noticia
- [SAP completa la adquisición de Reltio, mayo de 2026 (inglés)](https://news.sap.com/2026/05/sap-completes-acquisition-of-reltio/) · noticia
