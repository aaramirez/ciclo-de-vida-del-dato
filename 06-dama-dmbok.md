---
titulo: "Gobierno del dato y DAMA-DMBOK: las áreas de conocimiento"
curso: "Ciclo de vida y gobierno del dato: de la captura a la eliminación"
posicion: "Capítulo 06 de 16"
url: https://aaramirez.github.io/ciclo-de-vida-del-dato/06-dama-dmbok.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Gobierno del dato y DAMA-DMBOK: las áreas de conocimiento

*Valeria Saavedra, la directora financiera de Alimentos Ejemplo, le pregunta a Gabriela Ferreyra algo que parece sencillo: «¿qué es exactamente gobernar los datos y por dónde empezamos?». Este capítulo contesta con la rueda de las once áreas de conocimiento de DAMA-DMBOK, distingue el gobierno de la gestión, compara el DMBOK con la norma ISO/IEC 38505-1 y con el modelo DCAM, y termina con un consejo práctico: gobernar un dominio y no toda la empresa.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ciclo-de-vida-del-dato/06-dama-dmbok.html.

**Valeria Saavedra**, directora financiera de **Alimentos Ejemplo** (una empresa ficticia, con datos sintéticos), pasó la mañana en una reunión donde su cifra de 200.000 clientes activos chocó con los 231.500 de **Marcela Bustos**, la gerenta comercial. Al salir le dice a **Gabriela Ferreyra**, la jefa de datos: «Quiero que esto no vuelva a pasar. ¿Qué es exactamente gobernar los datos, y por dónde empezamos?». Es la mejor pregunta posible, y este capítulo es la respuesta corta: un mapa de todo lo que hay que cuidar (la rueda de **DAMA**, la *Data Management Association*, asociación de gestión de datos), la diferencia entre decidir y ejecutar, dos miradas más (una norma y un modelo de evaluación) y un consejo de arranque. El resto de la segunda parte baja cada pieza: los roles en el capítulo [7](https://aaramirez.github.io/ciclo-de-vida-del-dato/07-roles-y-politicas.html) y la madurez y el arranque en el [8](https://aaramirez.github.io/ciclo-de-vida-del-dato/08-madurez-y-arranque.html).

## El código de tránsito de los datos: sin reglas todos manejan, pero nadie llega

> **Imagínalo así.** El tránsito de una ciudad. Sin código de tránsito, cada conductor maneja bien según su criterio, y el resultado es un caos: nadie sabe quién tiene la preferencia, dos coches quedan frente a frente en una calle estrecha y cada semáforo funciona con su propio horario. El código no maneja los coches; dice **quién tiene la preferencia, qué señales valen y qué pasa si no se cumplen**. Los datos de una empresa son ese tránsito: muchos «conductores» (ventas, finanzas, tecnología) mueven datos por muchos caminos (el **ERP**, *Enterprise Resource Planning*, planificación de recursos empresariales; el **CRM**, *Customer Relationship Management*, gestión de la relación con clientes; las hojas de cálculo), y el **gobierno del dato** es el código que hace que todos lleguen.

Esa es la idea. El **gobierno del dato** (*data governance*) es el conjunto de decisiones, reglas y responsables que determinan quién puede hacer qué con los datos de la empresa, cómo se definen, cómo se protegen y cómo se sabe si se cuidan bien. No es un programa informático ni un proyecto de tecnología con fecha de fin: es un **acuerdo de la empresa sobre sus datos**, y por eso lo lidera el negocio, con la tecnología como apoyo.

Sin ese acuerdo pasa lo que le pasó a Alimentos Ejemplo. Cada área hizo lo razonable, con su sistema y su definición, y el resultado fue que la misma empresa tenía dos números para la misma pregunta y cuatro códigos para un proveedor (**Sebastián Prieto**, el gerente de compras, encontró que «Envases del Litoral» estaba dada de alta cuatro veces: PRV-0142, PRV-0877, PRV-1290 y PRV-1533, una por sede de compras). Ninguna de esas personas hizo algo mal. Lo que faltaba era el código de tránsito.

## Gobierno y gestión: quién decide y quién ejecuta

Dos palabras que se confunden y conviene separar desde el principio:

- El **gobierno del dato** decide. Fija las políticas y los estándares, nombra a los dueños, resuelve los conflictos entre áreas y supervisa si los resultados son los esperados.
- La **gestión de datos** (*data management*) ejecuta. Planifica, construye y opera lo que el gobierno decidió: diseña los sistemas, carga y mueve los datos, corrige errores, mide la calidad, archiva y borra.

La relación es la de un directorio y una gerencia: el directorio decide el rumbo y las reglas, la gerencia lo ejecuta, y le informa cómo va. En Alimentos Ejemplo, el **comité de gobierno del dato** (*data governance council*; lo preside Valeria y reúne a los dueños de dominio, al jefe de tecnología (**TI**, *Information Technology*, tecnologías de la información) y a Gabriela una vez al mes) **decide** que «cliente activo» es el cliente único con al menos una factura en los últimos 12 meses. **Diana Cuevas**, la analista de datos maestros, que es ***data steward*** (responsable del significado y la calidad del dato) de cliente, **ejecuta**: unifica los duplicados con esa regla. Si el comité no decide, Diana no sabe qué unificar; si Diana no ejecuta, la decisión del comité no cambia nada.

*Diagrama: **Gobierno decide, gestión ejecuta.** Dos carriles. Arriba, el gobierno del dato: fija políticas y estándares, nombra dueños de dominio, resuelve conflictos entre áreas y supervisa resultados; ejemplo: el comité que preside Valeria aprueba la definición de «cliente activo». Abajo, la gestión del dato: diseña y construye los sistemas, carga y opera los datos, corrige y mide la calidad, archiva y borra; ejemplo: Diana unifica los duplicados con las reglas aprobadas. Una flecha baja con las reglas y las directrices y otra sube con los resultados y los problemas.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/06-dama-dmbok.html#06-diagrama-1))

La frontera no siempre es nítida, y por eso el segundo laboratorio existe: hay tareas que parecen técnicas pero esconden una decisión (fijar un umbral, autorizar una excepción) y tareas que parecen decisiones pero solo aplican una regla ya acordada.

> **Laboratorio interactivo: Gobierno o gestión**
>
> Quince tareas de Alimentos Ejemplo (aprobar una política, cargar un archivo, definir un plazo, corregir un duplicado, fijar un semáforo, restaurar una copia). Para cada una, elige si es gobierno (decide) o gestión (ejecuta) y lee la explicación. El marcador te dice cuántas aciertas. Las que fallas suelen ser las que parecen técnicas pero esconden una decisión.
>
> Gobierno = decidir y fijar las reglas (quién manda sobre qué dato). Gestión = ejecutar y operar lo decidido (construir, cargar, corregir, borrar). Los casos son de Alimentos Ejemplo, una empresa ficticia con datos sintéticos.
>
> Se usa en la página: https://aaramirez.github.io/ciclo-de-vida-del-dato/06-dama-dmbok.html#06-lab-2

Hay otro matiz importante: **el gobierno no es un cargo, es un reparto de decisiones**. Quién decide qué (qué dueño aprueba una definición, qué decisiones reserva el comité) se escribe en la matriz de responsabilidades del capítulo [7](https://aaramirez.github.io/ciclo-de-vida-del-dato/07-roles-y-politicas.html).

## DAMA International y el DMBOK (*Data Management Body of Knowledge*, cuerpo de conocimiento de la gestión de datos): qué es y qué no es

**DAMA International** es una asociación internacional, sin fines de lucro y de voluntarios, de profesionales de la gestión de datos. Según su sitio, se fundó en 1980, tiene capítulos en decenas de países y es la entidad que certifica a los profesionales del dato con la **CDMP** (*Certified Data Management Professional*, profesional certificado en gestión de datos). Su obra más conocida es el **DMBOK**: la guía de conocimiento de la profesión. Su segunda edición, el **DAMA-DMBOK2**, es la vigente; en 2024 DAMA publicó una revisión que, según su página oficial, no cambió el marco ni las áreas de conocimiento ni sus definiciones: estandarizó términos, rehízo los diagramas y agregó, entre otras cosas, el gobierno y la ética de la inteligencia artificial. A diciembre de 2026, el **DMBOK 3.0** está en preparación: DAMA dice que el proyecto empezó en 2025 y avanza hacia su publicación, pero no publica una fecha.

Lo que el DMBOK **es**: un marco de referencia con principios, prácticas y funciones, que da a todo el mundo el mismo vocabulario y el mismo mapa. Sirve para saber qué temas existen, qué se espera de cada uno y cómo se relacionan.

Lo que **no es**: según el sitio de DAMA, no es un estándar prescriptivo, ni una regulación, ni un manual de tecnología. No dice qué producto comprar ni qué porcentaje de calidad exigir; dice qué preguntas hay que contestar. Por eso es útil en cualquier empresa y por eso no se «cumple»: se **usa como mapa**. Quien quiera una norma que se pueda auditar, mira la **ISO/IEC 38505-1**, más abajo (**ISO**, *International Organization for Standardization*, Organización Internacional de Normalización; **IEC**, *International Electrotechnical Commission*, Comisión Electrotécnica Internacional: las dos juntas publican esta norma).

### Práctica (en el navegador): Abre el sitio de DAMA y la página del DMBOK

No necesitas cuenta ni instalar nada. Abre dos páginas públicas:

1. El [sitio de DAMA International](https://dama.org), y busca quién es, cuántos capítulos tiene y qué certificación ofrece.
2. La [página «qué es la gestión de datos»](https://dama.org/what-is-data-management/), y busca cuántas áreas de conocimiento menciona. Luego la [página del DMBOK](https://dama.org/learning-resources/dama-data-management-body-of-knowledge-dmbok/), y busca qué dice que es y qué no es, qué cambió en la segunda edición y qué dice del DMBOK 3.0.
3. Compara con el [aviso de la revisión de 2024](https://dama.org/dama-dmbok-revision/): ¿qué cambió y qué no cambió?
4. Elige de la rueda del capítulo el área que más se parece a un problema de tu área de trabajo.

**Qué observar:** que DAMA describe el DMBOK como un marco de referencia y no como una regulación ni un manual de tecnología, que la revisión de 2024 no tocó las áreas de conocimiento y que el 3.0 todavía no existe. Si la página cambió desde esta redacción, manda la página. Al elegir tu área, fíjate en qué otras áreas necesita para funcionar: es lo que muestra la rueda.

## La rueda de DAMA: gobierno al centro y diez áreas alrededor

La obra más reconocida del DMBOK es su **rueda** (*DAMA wheel*): un círculo con **once áreas de conocimiento**. El [sitio de DAMA](https://dama.org/what-is-data-management/) explica que organiza la gestión de datos en 11 áreas de conocimiento; el gobierno de datos al centro es la forma en que el libro dibuja la rueda. Algunas fuentes cuentan diez áreas alrededor del gobierno, que es lo mismo. Las áreas, en el orden de la rueda, son:

1. **Gobierno de datos** (*data governance*): quién decide qué y con qué reglas. Es el centro: sin él, las otras diez funcionan cada una por su lado.
2. **Arquitectura de datos** (*data architecture*): el plano de qué datos hay, dónde viven y cómo se conectan.
3. **Modelado y diseño de datos** (*data modeling and design*): cómo se representa cada cosa y qué campos tiene.
4. **Almacenamiento y operaciones de datos** (*data storage and operations*): dónde se guardan, cómo se respaldan y cómo se mantienen funcionando.
5. **Seguridad de datos** (*data security*): quién ve, cambia o borra cada dato.
6. **Integración e interoperabilidad de datos** (*data integration and interoperability*): cómo se mueven y se combinan entre sistemas.
7. **Documentos y contenido** (*document and content management*): los datos no estructurados (contratos, correos, grabaciones).
8. **Datos maestros y de referencia** (*reference and master data*): la versión única del cliente, el proveedor o el producto.
9. **Almacenes de datos e inteligencia de negocio** (*data warehousing and business intelligence*): juntar los datos para analizarlos y mostrar cifras.
10. **Metadatos** (*metadata*): los datos sobre los datos: qué significan, de dónde vienen, quién responde.
11. **Calidad de datos** (*data quality*): si el dato sirve para la decisión que se toma con él.

El sitio de DAMA nombra algunas de estas áreas como ejemplo (gobierno, calidad, metadatos, arquitectura, modelado y seguridad); los nombres completos de las once son los de la segunda edición del DMBOK, y se pueden contrastar en el libro.

*Diagrama: **La rueda de las once áreas de conocimiento de DAMA-DMBOK.** En el centro, el gobierno de datos. Alrededor, en el sentido de las agujas del reloj: arquitectura de datos; modelado y diseño de datos; almacenamiento y operaciones; seguridad de datos; integración e interoperabilidad; documentos y contenido; datos maestros y de referencia; almacenes de datos e inteligencia de negocio; metadatos; y calidad de datos.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/06-dama-dmbok.html#06-diagrama-2))

La rueda sirve para dos cosas. Primero, como **lista de verificación**: si una empresa descubre que no tiene a nadie ocupándose de metadatos, o que su seguridad no habla con su calidad, ve el hueco. Segundo, como **recordatorio de que las áreas se tocan**: la calidad necesita metadatos (para saber qué significa «válido»), los datos maestros necesitan integración (para juntar los registros) y todo necesita gobierno (para decidir). El primer laboratorio te deja recorrerla con los problemas de Alimentos Ejemplo.

> **Laboratorio interactivo: La rueda de DAMA**
>
> Haz clic en cada una de las once áreas (o usa la tecla Tab y Enter) y lee qué pregunta responde, qué problema de Alimentos Ejemplo resuelve y con qué otras áreas se toca; las vecinas se iluminan en naranja y puedes saltar de una a otra desde los botones. Empieza por el centro, el gobierno, y por «Datos maestros», que es donde cayó el proveedor dado de alta cuatro veces.
>
> Haz clic (o usa Tab y Enter) en cualquier área, también en el centro. Las áreas en naranja son las que se tocan con la elegida. Los problemas son los de Alimentos Ejemplo (empresa ficticia, datos sintéticos); las preguntas de cada área son una lectura didáctica de este curso, no el texto del DMBOK.
>
> Se usa en la página: https://aaramirez.github.io/ciclo-de-vida-del-dato/06-dama-dmbok.html#06-lab-1

Cada capítulo de este curso es un zoom sobre una o dos áreas de la rueda: la arquitectura y el almacenamiento en los capítulos [3](https://aaramirez.github.io/ciclo-de-vida-del-dato/03-capturar-y-almacenar.html) y [14](https://aaramirez.github.io/ciclo-de-vida-del-dato/14-arquitecturas-y-ciclo-de-vida.html), la calidad en el [9](https://aaramirez.github.io/ciclo-de-vida-del-dato/09-calidad-del-dato.html) y el [10](https://aaramirez.github.io/ciclo-de-vida-del-dato/10-medir-la-calidad.html), los datos maestros en el [11](https://aaramirez.github.io/ciclo-de-vida-del-dato/11-datos-maestros.html), los metadatos en el [12](https://aaramirez.github.io/ciclo-de-vida-del-dato/12-metadatos-catalogo-linaje.html) y la seguridad en el [13](https://aaramirez.github.io/ciclo-de-vida-del-dato/13-seguridad-y-cumplimiento.html). Y cada área pesa más en unas etapas del ciclo de vida que en otras. La figura siguiente es **una lectura de este curso**, no una tabla de DAMA: muestra en qué etapas del ciclo de las siete del capítulo [2](https://aaramirez.github.io/ciclo-de-vida-del-dato/02-etapas-del-ciclo.html) pesa cada área.

*Diagrama: **La rueda frente al ciclo de vida.** Una matriz de once filas (las áreas de DAMA) y siete columnas (las etapas del ciclo, de 1 creación o captura a 7 eliminación). Un punto marca dónde pesa cada área. El gobierno y los metadatos están en las siete etapas; la seguridad pesa en el almacenamiento, el uso, el archivo, la retención y la eliminación; el modelado, en la creación y el almacenamiento; la calidad y los datos maestros, en la creación, el uso y la transformación. Es una lectura de este curso, no una tabla de DAMA.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/06-dama-dmbok.html#06-diagrama-6))

*En la práctica,* las áreas de la rueda se apoyan en sistemas concretos: el **catálogo de datos** (*data catalog*: el inventario de qué datos hay y dónde) y el **glosario de negocio** (*business glossary*: la lista de términos del negocio con su definición aprobada) sostienen los metadatos (por ejemplo, los proyectos abiertos DataHub y OpenMetadata, o productos comerciales como Collibra, Alation o Microsoft Purview); las herramientas de calidad y de datos maestros sostienen esas dos áreas; el almacén de datos sostiene la inteligencia de negocio. El capítulo [16](https://aaramirez.github.io/ciclo-de-vida-del-dato/16-tecnologia-del-gobierno.html) las compara; aquí basta saber que el mapa existe antes que la herramienta.

## Otras visiones: ISO/IEC 38505-1 sobre gobierno de los datos y el marco de DCAM (*Data Management Capability Assessment Model*) del EDM Council

El DMBOK no es la única mirada. Dos más, la norma y el modelo del **EDM Council** (*Enterprise Data Management Council*, consejo de gestión de datos empresariales, una asociación del sector), muy distintas entre sí, ayudan a entender qué es cada cosa.

La **ISO/IEC 38505-1** es una **norma internacional** sobre el **gobierno de los datos** (*governance of data*), cuyo título completo es «Tecnología de la información. Gobierno de los datos. Parte 1: aplicación de ISO/IEC 38500 al gobierno de los datos». Su público es distinto: no el profesional del dato, sino los **órganos de gobierno** de la organización (la alta dirección y el directorio). Aplica a los datos los principios y el modelo de la ISO/IEC 38500, la norma de gobierno de las tecnologías de la información, y trata al gobierno de los datos como una parte del gobierno de TI, que a su vez es parte del gobierno corporativo. A diciembre de 2026, según la ficha de ISO, la edición vigente es la **segunda, publicada en agosto de 2026** (ISO/IEC 38505-1:2026), que reemplazó a la de 2017; este curso no resume el texto nuevo más allá de lo que dice su ficha.

El **DCAM** (*Data Management Capability Assessment Model*, modelo de evaluación de la capacidad de gestión de datos) es el marco del **EDM Council** (que en su sitio actual figura como EDM Association). No es un libro de conocimiento sino un modelo para **medir**: en su versión 3 tiene 8 componentes, 34 capacidades y 101 subcapacidades, y puntúa cada capacidad según la participación de las personas, la solidez del proceso y la evidencia que lo respalda. Su acceso está reservado a las empresas miembro. Cómo se usa para medir el nivel de una empresa es tema del capítulo [8](https://aaramirez.github.io/ciclo-de-vida-del-dato/08-madurez-y-arranque.html).

*Diagrama: **Tres visiones, tres usos.** Tres columnas. DAMA-DMBOK: cuerpo de conocimiento para profesionales de datos, con once áreas y el gobierno al centro; no es una norma ni una regulación; DMBOK2 revisado en 2024 y DMBOK 3.0 en preparación, sin fecha publicada por DAMA. ISO/IEC 38505-1: norma de gobierno de los datos para los órganos de gobierno, que aplica ISO/IEC 38500; segunda edición de agosto de 2026. DCAM: modelo del EDM Council para evaluar capacidades, versión 3 con 8 componentes, 34 capacidades y 101 subcapacidades, para empresas miembro.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/06-dama-dmbok.html#06-diagrama-3))

Se complementan: el DMBOK dice **qué existe y qué se hace**, la ISO 38505-1 dice **cómo se enmarca desde la dirección** y el DCAM permite **medir qué tan bien se hace**. Una empresa suele tomar el vocabulario y el mapa del DMBOK y, si necesita certificar o auditar, apoyarse en la norma.

### Práctica (en el navegador): Compara la ficha de la norma y el modelo DCAM

Abre dos páginas públicas y compara con la figura de las tres visiones. No necesitas cuenta.

1. La [ficha de ISO/IEC 38505-1 en el comité de ISO](https://committee.iso.org/standard/87195.html): busca el título, el año de la edición y a quién se dirige.
2. La [página de DCAM del EDM Council](https://edmcouncil.org/frameworks/dcam/): busca cuántos componentes y capacidades tiene y quién puede acceder.

**Qué observar:** que la norma está dirigida a quienes gobiernan la organización y no a quienes operan los datos, y que DCAM se describe como un modelo de evaluación, con acceso para miembros. Compara con el DMBOK: ¿cuál de los tres usarías para explicarle qué es el gobierno del dato a un directorio? ¿Cuál para medir tu área? Si las páginas cambiaron desde esta redacción, manda la página.

## Los beneficios de gobernar y el costo de no hacerlo: argumentos para el comité de dirección

Un comité de dirección no se convence con definiciones sino con consecuencias. Los argumentos más fuertes salen de las propias cifras de la empresa:

- **Una sola cifra.** Con una definición aprobada de «cliente activo», Finanzas y Comercial dan el mismo número, 200.000, y se acaban las reuniones para ver cuál tiene razón. Sin ella, dos cifras (200.000 y 231.500) y una reunión por trimestre para discutirlas. (La diferencia son 31.500: 18.900 registros duplicados en el CRM y 12.600 clientes que no compran hace más de un año y siguen marcados «activo».)
- **Un proveedor, un registro.** El maestro de proveedores tiene 1.240 registros para 1.104 proveedores reales, 136 duplicados: unicidad de 89,0 %. Con gobierno, cada alta se busca antes de crearse; sin él, un mismo proveedor cobra con cuatro códigos y es imposible saber cuánto se le compra.
- **Un dueño con nombre.** Cuando alguien pregunta «¿de quién es este dato?», con gobierno hay una persona; sin él, la pregunta rebota entre áreas y se resuelve con quien responda primero.
- **Plazos escritos y borrado probado.** Con gobierno, cada dato tiene un plazo y se borra al vencer (capítulo [5](https://aaramirez.github.io/ciclo-de-vida-del-dato/05-archivo-retencion-eliminacion.html)); sin él, sobran datos que son un pasivo y las supresiones pedidas por los clientes no se cumplen.

*Diagrama: **Cuatro argumentos para el comité de dirección.** Dos columnas, con gobierno y sin gobierno, y cuatro filas: una definición de «cliente activo» (una cifra, 200.000, contra dos, 200.000 y 231.500); un proveedor, un registro (el maestro con un registro por proveedor contra «Envases del Litoral» cuatro veces y 1.240 registros para 1.104 proveedores); un dueño con nombre por dominio (se sabe a quién preguntar contra nadie responde); y plazos escritos y borrado probado (se cumple la ley y se ahorra contra sobran datos y se incumplen supresiones).* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/06-dama-dmbok.html#06-diagrama-4))

Una precaución al argumentar: **el gobierno cuesta** (tiempo de personas, herramientas, decisiones que a algunos no les gustan). Los argumentos deben ser honestos: no se vende como «ahorro de millones» sino como reducción de discusiones, de riesgos y de trabajo repetido, medible con indicadores simples (cuántas cifras distintas hay, cuántos duplicados, cuántos plazos sin dueño). Cómo se miden se ve en el capítulo [8](https://aaramirez.github.io/ciclo-de-vida-del-dato/08-madurez-y-arranque.html).

## Por dónde empezar: gobernar un dominio y no toda la empresa

El error más común es querer gobernar las 20 áreas y los 60 procesos a la vez. La rueda tiene once áreas y la empresa tiene decenas de conjuntos de datos: intentar todo produce un proyecto de dos años, un comité aburrido y ningún resultado. La alternativa es **empezar por un dominio**. Un **dominio de datos** (*data domain*) es un grupo de datos que tratan de lo mismo y tienen un dueño: en Alimentos Ejemplo hay cinco, cliente, producto, proveedor, empleado y finanzas, que se presentan en el capítulo [7](https://aaramirez.github.io/ciclo-de-vida-del-dato/07-roles-y-politicas.html).

La receta, en cinco pasos:

1. **Elegir el dominio que más duele.** En Alimentos Ejemplo, el cliente: dos cifras en conflicto, 31.500 de diferencia.
2. **Nombrar a las personas.** Una dueña (Marcela, que responde por el dominio) y un *data steward* (Diana, que cuida su significado y su calidad).
3. **Acordar definiciones y reglas.** La definición de «cliente activo» y unas pocas reglas de calidad que se puedan verificar.
4. **Medir y publicar el resultado.** Un semáforo del dominio, visible para todos: el del cliente está en rojo, con 92,3 %.
5. **Ampliar.** Con lo aprendido, el siguiente dominio: el proveedor, con Sebastián.

*Diagrama: **Cinco pasos para empezar.** Cinco tarjetas en fila: elegir el dominio que más duele (el cliente, con 231.500 contra 200.000), nombrar dueño y *data steward* (Marcela y Diana), acordar definiciones y reglas, medir y publicar el semáforo (cliente en rojo, 92,3 %) y ampliar al siguiente dominio (el proveedor, con Sebastián). Una flecha de regreso indica que cada vuelta enseña algo para el siguiente dominio.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/06-dama-dmbok.html#06-diagrama-5))

La ventaja de empezar chico es doble. Hay resultados visibles en meses (un número que ya no se discute), y se aprende qué decisiones cuestan trabajo antes de pedirle algo a toda la empresa. La desventaja es que mientras tanto otros dominios siguen sin gobierno: se acepta a conciencia, y por eso la hoja de ruta con victorias tempranas y apuestas largas es el tema del capítulo [8](https://aaramirez.github.io/ciclo-de-vida-del-dato/08-madurez-y-arranque.html).

La idea clave: **El gobierno del dato no es un proyecto de tecnología: es acordar quién decide qué sobre cada dato.**

### Pruébate

- **¿Qué diferencia hay entre gobierno del dato y gestión de datos?**
  Respuesta: El gobierno decide (políticas, estándares, dueños, conflictos, supervisión) y la gestión ejecuta (diseña, carga, corrige, mide, archiva y borra lo que el gobierno decidió).
- **¿Qué es el DMBOK y qué dice DAMA que no es?**
  Respuesta: Es el cuerpo de conocimiento de la gestión de datos de DAMA International, un marco de referencia con principios, prácticas y funciones. DAMA dice que no es un estándar prescriptivo, ni una regulación, ni un manual de tecnología.
- **¿Cuántas áreas tiene la rueda de DAMA y cuál va al centro?**
  Respuesta: Once áreas de conocimiento, con el gobierno de datos al centro y diez alrededor: arquitectura, modelado y diseño, almacenamiento y operaciones, seguridad, integración e interoperabilidad, documentos y contenido, datos maestros y de referencia, almacenes de datos e inteligencia de negocio, metadatos y calidad.
- **¿Para quién está pensada la ISO/IEC 38505-1 y en qué se distingue del DCAM?**
  Respuesta: La norma se dirige a los órganos de gobierno (la alta dirección) y aplica a los datos el modelo de ISO/IEC 38500; el DCAM es un modelo del EDM Council para evaluar el nivel de las capacidades de gestión de datos.
- **¿Por qué se recomienda gobernar un dominio y no toda la empresa a la vez?**
  Respuesta: Porque empezar por el dominio que más duele da resultados visibles en meses y enseña qué decisiones cuestan trabajo, mientras que un proyecto sobre todo a la vez tarda mucho y no muestra nada.
- **¿Qué cinco pasos tiene el arranque con el dominio cliente de Alimentos Ejemplo?**
  Respuesta: Elegir el dominio que más duele, nombrar dueña y *data steward* (Marcela y Diana), acordar la definición y las reglas, medir y publicar el semáforo (cliente en rojo, 92,3 %) y ampliar al siguiente dominio, el proveedor.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué niveles de certificación tiene el CDMP y qué se examina en cada uno?
   Pista: busca «CDMP certification levels DAMA».
2. ¿Qué son los seis principios de ISO/IEC 38500 para el gobierno de las tecnologías de la información?
   Pista: busca «ISO/IEC 38500 principles».
3. ¿Qué es **COBIT** (*Control Objectives for Information and Related Technologies*) y qué relación tiene con el gobierno de las tecnologías de la información?
   Pista: busca «COBIT IT governance framework».
4. ¿Qué es un *data mesh* y qué propone sobre gobernar los datos por dominios?
   Pista: busca «data mesh federated computational governance».

### Para saber más

- [DAMA International: DAMA-DMBOK (inglés)](https://dama.org/learning-resources/dama-data-management-body-of-knowledge-dmbok/) · referencia
- [DAMA International: revisión del DMBOK2 de 2024 (inglés)](https://dama.org/dama-dmbok-revision/) · referencia
- [ISO/IEC 38505-1:2026: ficha de la norma (inglés)](https://committee.iso.org/standard/87195.html) · referencia
- [EDM Council: DCAM (inglés)](https://edmcouncil.org/frameworks/dcam/) · referencia
