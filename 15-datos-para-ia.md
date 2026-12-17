---
titulo: "El ciclo de vida de los datos para IA: entrenar, sintetizar y rendir cuentas"
curso: "Ciclo de vida y gobierno del dato: de la captura a la eliminación"
posicion: "Capítulo 15 de 16"
url: https://aaramirez.github.io/ciclo-de-vida-del-dato/15-datos-para-ia.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El ciclo de vida de los datos para IA: entrenar, sintetizar y rendir cuentas

*El equipo de analítica de Alimentos Ejemplo quiere entrenar el modelo «Riesgo de abandono» con los datos de clientes, y Gabriela Ferreyra tiene que contestar tres preguntas antes de decir que sí: de dónde salen esos datos, con qué derecho se usan y qué pasa si un cliente pide borrarlos. Este capítulo muestra cómo el ciclo de vida del dato gana etapas propias cuando el dato alimenta un modelo, qué sesgos nacen en los datos, qué sirven y qué no los datos sintéticos, cómo se documenta un conjunto de datos y qué significa sacar un dato de un modelo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ciclo-de-vida-del-dato/15-datos-para-ia.html.

El equipo de analítica de **Alimentos Ejemplo** quiere entrenar un modelo que avise qué clientes están por dejar de comprar. Lo llama «Riesgo de abandono» y, como vimos en el [capítulo 12](https://aaramirez.github.io/ciclo-de-vida-del-dato/12-metadatos-catalogo-linaje.html), ya es uno de los tres consumidores de la vista `dw.v_clientes_activos`. **Gabriela Ferreyra**, jefa de datos y gobierno del dato, no se opone: pero antes de decir que sí quiere respuestas a tres preguntas. ¿De dónde salen los datos con que aprenderá el modelo? ¿Tiene la empresa derecho a usarlos para eso? ¿Qué pasa el día que un cliente pida que borren sus datos? Son las mismas preguntas del resto del curso, con una diferencia: ahora el dato no solo se guarda y se consulta, también **se aprende**.

Todo lo de este capítulo vale para un modelo propio y para un servicio de **inteligencia artificial** (IA, *artificial intelligence*) que se contrata. La **regulación** de la IA (qué exigen las leyes, cómo se evalúa el riesgo, la ética) está en el curso [«IA responsable»](https://aaramirez.github.io/ia-responsable/); aquí solo se ve el lado de los **datos**. Hay tres laboratorios, y una práctica con código en la sección de datos sintéticos.

## El cocinero que aprende de recetas ajenas: de dónde vienen los datos con que aprende un modelo

Imagina un cocinero que aprende leyendo miles de recetas. Cocina bien lo que vio. Pero si las recetas eran solo de una región, no sabrá hacer las demás; si alguna estaba mal anotada, repetirá el error; y si algunas eran secretos de otro restaurante, el problema no es que cocine mal: es que no debió leerlas.

> **Imagínalo así.** El cocinero y las recetas. Un **modelo** (*model*) de inteligencia artificial es un cocinero que aprende de ejemplos: lo que cocina depende de las recetas que leyó. Los **datos de entrenamiento** (*training data*) son esas recetas. Quien responde por el plato responde también por las recetas: de dónde salieron, si podía usarlas y si eran representativas.

Los datos con que aprende o trabaja un modelo salen de cuatro lugares, y cada uno tiene un dueño y unas reglas distintas:

- **Datos propios**: los de los sistemas de la empresa (el ERP, *Enterprise Resource Planning*, sistema de gestión de la empresa; el CRM, *Customer Relationship Management*, el de clientes y vendedores; el punto de venta y la tienda en línea). Son los más fáciles de gobernar porque ya tienen dueño de dominio, pero su finalidad original no era entrenar modelos.
- **Datos de terceros**: comprados o recibidos de un socio, con una licencia que dice qué se puede hacer con ellos.
- **Datos públicos o abiertos**: encontrados en internet o publicados con una licencia abierta. «Público» no significa «libre de usar para cualquier cosa».
- **Datos sintéticos** (*synthetic data*): fabricados por un programa para parecerse a los reales (se explican en una sección propia).

*Diagrama: **El ciclo de vida de los datos para IA.** Seis etapas en dos filas: arriba, recolección, etiquetado y partición; abajo, de derecha a izquierda, entrenamiento, uso en producción y reentrenamiento. Una flecha sube de reentrenamiento a recolección con los datos nuevos y los datos retirados. Cada caja trae la pregunta de gobierno de esa etapa.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/15-datos-para-ia.html#15-diagrama-1))

Fíjate en que la figura **no es una línea recta sino una vuelta**: un modelo se reentrena, y cada vuelta cambia los datos. Eso es lo nuevo frente al ciclo de siete etapas del [capítulo 2](https://aaramirez.github.io/ciclo-de-vida-del-dato/02-etapas-del-ciclo.html): un dato puede estar guardado, archivado y hasta borrado de la fuente, y seguir «vivo» dentro de un modelo.

## Etapas propias de la IA: recolección, etiquetado, partición en entrenamiento, validación y prueba, uso en producción y reentrenamiento

Estas son las etapas de la figura, con su pregunta de gobierno:

1. **Recolección** (*collection*): reunir los datos. La pregunta es la procedencia: ¿de qué sistema salen, con qué consentimiento y con qué licencia? El catálogo y el linaje del [capítulo 12](https://aaramirez.github.io/ciclo-de-vida-del-dato/12-metadatos-catalogo-linaje.html) se usan aquí: un conjunto de entrenamiento sin linaje es un conjunto del que nadie puede responder.
2. **Etiquetado** (*labeling*): ponerle a cada ejemplo la respuesta correcta. Para «Riesgo de abandono», una etiqueta es «este cliente dejó de comprar en los seis meses siguientes». Etiqueta una persona, una regla o otro modelo, y su criterio queda dentro de los datos.
3. **Partición** (*splitting*): repartir los ejemplos en tres conjuntos. El de **entrenamiento** (*training set*) es con el que el modelo aprende; el de **validación** (*validation set*) sirve para comparar versiones y afinar ajustes; el de **prueba** (*test set*) se guarda y se mira **una sola vez**, al final, como un examen sorpresa.
4. **Entrenamiento y evaluación**: se ajusta el modelo y se mide qué tan bien acierta. La pregunta de gobierno es qué muestra y qué versión de los datos se usó, para poder repetirlo.
5. **Uso en producción** (*inference*, en inglés; usar el modelo ya entrenado): el modelo recibe datos nuevos, como la actividad de un cliente de hoy. Aquí aparece el segundo problema de datos: qué datos lee el modelo para dar su respuesta y quién aprobó que los lea.
6. **Reentrenamiento** (*retraining*): con el tiempo los clientes cambian y el modelo envejece, así que se vuelve a entrenar con datos más recientes. Cada reentrenamiento es una nueva ocasión para meter datos que no debían estar, o para sacar los que ya no deben.

La partición es la etapa donde más fácil se engaña uno sin querer. Con 1.000 clientes de ejemplo, un reparto típico es 700 para entrenar, 150 para validar y 150 para probar. Lo malo no es el reparto sino lo que se cuela entre los conjuntos: el nombre técnico es **fuga de información** (*data leakage*), y ocurre cuando el modelo ve en el entrenamiento algo que en la vida real todavía no sabría, como la columna «se dio de baja el mes siguiente», o cuando un mismo cliente, duplicado en dos sistemas, queda en el conjunto de entrenamiento y en el de prueba.

*Diagrama: **La partición y la fuga.** Una barra reparte 1.000 clientes en 700, 150 y 150. Debajo, el papel de cada conjunto. Abajo, un recuadro de fuga: con una columna del futuro dentro, la exactitud sube a 97 % en validación y en producción es de 72 %.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/15-datos-para-ia.html#15-diagrama-2))

El primer laboratorio te deja ensuciar la partición a propósito. Elige un reparto, activa la columna del futuro, reparte los duplicados al azar y mira cuánto se infla el resultado respecto de lo que vendrá en producción. Mira también qué pasa con el margen de error cuando la prueba queda con solo diez clientes: el número casi no significa nada.

> **Laboratorio interactivo: Partición sin trampa**
>
> Reparte 1.000 clientes de Alimentos Ejemplo en entrenamiento, validación y prueba, y activa o no las dos trampas: la columna «dio de baja el mes siguiente» (información del futuro) y los clientes duplicados repartidos entre conjuntos. Dos barras comparan lo que dice el informe con lo que pasará en producción (72 % de aciertos en el modelo de ejemplo), y la lectura da el margen de error según el tamaño de la prueba. Las cifras son ilustrativas.
>
> Se usa en la página: https://aaramirez.github.io/ciclo-de-vida-del-dato/15-datos-para-ia.html#15-lab-1

Si no sabes programar, no importa: lo que el laboratorio enseña es de gobierno. La prueba es la única medida honesta del modelo, y por eso su contenido es un dato que se **protege**: nadie ajusta el modelo mirando la prueba.

## Procedencia y derechos: licencias, consentimiento, propiedad intelectual y datos personales en el entrenamiento

La **procedencia** (*provenance*) es la historia de un dato: quién lo creó, de dónde salió, qué le pasó en el camino. Es el linaje del capítulo 12 aplicado a un conjunto de entrenamiento. Y a la procedencia se le suma una segunda pregunta que en el ciclo común se hace menos: los **derechos**, es decir, con qué permiso se puede usar el dato **para entrenar**.

Hay cuatro fuentes de permiso, y cada una se consulta con el área que la gobierna:

- **Licencia**: un conjunto de terceros o abierto trae una licencia que dice si se permite uso comercial, si hay que citar al autor o si se puede redistribuir lo derivado. Hay licencias que permiten leer pero no entrenar.
- **Consentimiento y finalidad**: un dato personal se recogió para una finalidad (facturar un pedido, atender un reclamo). Usarlo para entrenar un modelo es otra finalidad. Las leyes de datos personales de la región, que el [capítulo 13](https://aaramirez.github.io/ciclo-de-vida-del-dato/13-seguridad-y-cumplimiento.html) resume en forma general, suelen exigir que el uso sea compatible con lo que se informó al titular; qué aplica en cada caso lo confirma el área jurídica.
- **Propiedad intelectual**: textos, imágenes o códigos de otros pueden tener autor. La discusión legal sobre entrenar con obras ajenas sigue abierta y cambia de país en país: es una de las razones por las que no se decide solo desde datos.
- **Contrato con el cliente o el proveedor**: un contrato puede prohibir usar sus datos para fines distintos del servicio.

> **En la práctica.** En Alimentos Ejemplo, Gabriela agrega una pregunta al formulario con que el equipo de analítica pide datos para un modelo: «¿Para qué se van a usar y qué dominios cubren?». Cada conjunto pasa por su dueño de dominio. Los datos de clientes los aprueba **Marcela Bustos**, dueña del dominio cliente; los datos de empleados, **Julieta Olmedo**. Si el conjunto trae datos personales, se aplica lo que dice la clasificación del capítulo 13: como mínimo, Confidencial.

Un detalle práctico: **el texto libre es el escondite favorito de los datos personales**. En la tabla de clientes de ejemplo, la columna `notas` está casi vacía, pero en los pocos casos que tiene valor aparecen cosas como «Dueña: Sra. Pérez, celular…» o «Cédula del dueño…». Un modelo entrenado con esa columna aprende, junto con el resto, un número de teléfono. Por eso el primer paso de recolección es una pasada con el clasificador del capítulo 13, y el segundo, una revisión humana de las columnas de texto.

## Sesgos que nacen en los datos: muestras no representativas, etiquetas sesgadas y variables sustitutas

Un **sesgo** (*bias*), en este contexto, es una desviación sistemática de los datos que el modelo aprende y repite. No hace falta mala intención: nace de cómo se juntaron los datos. Tres orígenes se repiten:

- **Muestra no representativa** (*unrepresentative sample*): el conjunto no se parece a la población donde se usará el modelo. Si «Riesgo de abandono» se entrena casi solo con clientes del Norte, será bueno en el Norte y malo en el Sur.
- **Etiquetas sesgadas** (*biased labels*): quien etiquetó puso su criterio. Si cada vendedor marcó como «cliente de riesgo» a las tiendas que le parecían pequeñas, el modelo aprende el criterio del vendedor, no el riesgo.
- **Variables sustitutas** (*proxy variables*): una columna inocente que hace de otra. Aunque se quite el tamaño del negocio de los datos, la ciudad o el código de la zona pueden delatarlo. El modelo la usa sin que nadie lo haya decidido.

*Diagrama: **Tres lugares donde nace un sesgo.** Tres columnas: muestra no representativa, etiquetas sesgadas y variables sustitutas. Cada una dice qué pasa y trae un ejemplo de Alimentos Ejemplo. Abajo, una franja: el modelo aprende el patrón y lo repite a escala.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/15-datos-para-ia.html#15-diagrama-3))

Lo traicionero es que **el promedio esconde al grupo que falla**. Un modelo con 10 % de error en general puede tener 30 % en el grupo que casi no apareció en el entrenamiento. En el segundo laboratorio mueves la composición del entrenamiento (Norte, Centro y Sur, con las proporciones de la muestra de clientes: 32,5 %, 34 % y 33,5 %) y ves la tasa de error de cada grupo. La casilla de dar más peso a los grupos escasos es una de las técnicas que existen: ayuda, pero no reemplaza tener datos de ese grupo.

> **Laboratorio interactivo: Muestra sesgada**
>
> Mueve cuánto pesan el Norte y el Centro en el entrenamiento (el Sur es lo que queda) y mira la composición contra la de los clientes de la muestra (32,5 %, 34 % y 33,5 %) y la tasa de error del modelo en cada región. Hay tres composiciones de ejemplo y una casilla para dar más peso a los grupos escasos. La lectura dice el error medio, el peor grupo y la brecha. Las cifras son ilustrativas.
>
> Se usa en la página: https://aaramirez.github.io/ciclo-de-vida-del-dato/15-datos-para-ia.html#15-lab-2

Qué hace la gobernanza ante esto: no promete eliminar el sesgo (no se puede), sino **hacerlo visible y documentado**. Medir el error por grupo, no solo el promedio, y dejar escrito cómo se juntó la muestra y quién etiquetó. La ética y la regulación de qué sesgos son inaceptables están en [«IA responsable»](https://aaramirez.github.io/ia-responsable/).

## Datos sintéticos: qué resuelven, qué no resuelven y cuándo siguen revelando datos reales

Un **dato sintético** (*synthetic data*) es un dato fabricado por un programa para parecerse a los reales sin ser los reales. Se usan por tres motivos: probar sistemas sin exponer datos personales, completar casos raros que casi no existen y compartir con un tercero algo parecido a la tabla de clientes sin entregarla. Todo el ejemplo de este curso es sintético, y se dice así.

Pero «sintético» no es sinónimo de «seguro» ni de «fiel». Cualquier generador copia lo que ve; si ve poco, inventa mal; y si ve mucho de una sola cosa, la repite. Hay un punto práctico: la **calidad** de lo sintético depende de la calidad de lo real. Un error en los datos reales se hereda.

En la práctica se hace una prueba sencilla. El proyecto del curso trae un generador deliberadamente ingenuo (sortea los valores de cada columna por separado, tomándolos de los registros reales) para que veas sus límites. Esta sección tiene código; si no programas, lee el primer párrafo de la práctica y salta al laboratorio de la sección siguiente.

### Práctica (en la terminal): Genera 500 clientes sintéticos y compáralos con los 200 reales

Necesitas el proyecto `cvd-ejemplo`: la descarga y la preparación están en el [capítulo 1](https://aaramirez.github.io/ciclo-de-vida-del-dato/01-el-dato-como-activo.html) y en su `README.md`. Desde la carpeta `cvd-ejemplo`, corre el generador:

```
# Windows
python -m cvd sintetico clientes-ejemplo.csv --n 500

# macOS y Linux
python3 -m cvd sintetico clientes-ejemplo.csv --n 500
```

El comando lee los 200 registros reales, genera 500 sintéticos con una semilla fija (7, para que te dé lo mismo que a mí), los guarda en `salida/` y los compara. La salida real es esta:

```
200 registros reales → 500 sintéticos (semilla 7), en sintetico.csv

estadística                 real    sintético
--------------------------  ------  ---------
límite de crédito: media    66.942  58.129   
límite de crédito: mediana  10.000  10.000   

segmento          real  %       sintético  %     
----------------  ----  ------  ---------  ------
Tienda de barrio  114   57,0 %  300        60,0 %
Distribuidor      53    26,5 %  112        22,4 %
Supermercado      21    10,5 %  57         11,4 %
En línea          8     4,0 %   23         4,6 % 
Exportador        4     2,0 %   8          1,6 % 

Caso raro «Exportador»: 4 reales, 8 sintéticos.
Registros sintéticos con una ciudad de otra región: 324 de 500 (la relación se rompió)
Sintéticos con el mismo nombre, ciudad y contacto que un cliente real: 3
Nombres reales copiados tal cual: 500 de 500
```

1. Compara la media y la mediana del límite de crédito. La media baja de 66.942 a 58.129 y la mediana se mantiene en 10.000.
2. Mira la tabla de segmentos y compara los porcentajes.
3. Busca el caso raro «Exportador» y la línea de la ciudad de otra región.
4. Abre `salida/sintetico.csv` y busca algún nombre que ya viste en `datos/clientes-ejemplo.csv`.

**Qué observar:** se conserva lo grande: la mediana (10.000 contra 10.000) y los porcentajes de los segmentos principales (Tienda de barrio 57,0 % contra 60,0 %). Cambia lo que dependía de pocos casos: la media real está inflada por un error sembrado de 9.999.999 en un solo registro, y al sortear valores el generador lo repite menos veces que en la tabla real; por eso la media sintética baja y la mediana no. Los 4 «Exportador» reales pasan a 8 registros, aunque su porcentaje baja de 2,0 % a 1,6 %: con tan pocos casos, el azar del generador decide. Se rompe la relación entre columnas: en 324 de 500 registros la ciudad es de otra región, porque el generador mezcló cada columna por separado. Y se **filtra** lo real: los 500 sintéticos traen un nombre real copiado tal cual y 3 coinciden en nombre, ciudad y contacto con un cliente real. Un generador mejor evitaría la ruptura de relaciones, pero la fuga de datos reales solo se descarta con una prueba como esta.

*Diagrama: **Qué se conserva y qué no en un conjunto sintético ingenuo.** Una tabla con seis filas (media y mediana del límite de crédito, el segmento raro Exportador, la ciudad de otra región, los nombres copiados y los registros idénticos a uno real) con la cifra real, la sintética y un veredicto: se conserva, cambia, se distorsiona, se rompe o se filtra.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/15-datos-para-ia.html#15-diagrama-4))

Hay técnicas para reducir el riesgo de filtración, como agregar ruido calculado a los datos (la **privacidad diferencial**, *differential privacy*, que se ve a fondo en «Protección de datos»). Y la regla de gobierno: **un conjunto sintético hecho a partir de datos personales hereda su clasificación hasta que se pruebe que no revela a nadie**. La prueba de arriba (¿hay nombres reales copiados?) es la mínima.

## Documentar los datos: *datasheets for datasets* (hojas de datos para conjuntos de datos) y el estándar de metadatos Croissant

Un aparato eléctrico trae una hoja de especificaciones: qué hace, con qué voltaje, qué no debe hacer. Un conjunto de datos casi nunca. En 2018, **Timnit Gebru** y otros seis autores propusieron que cada conjunto de datos lleve una **hoja de datos** (*datasheet for datasets*), un documento con preguntas que quien lo creó responde. El artículo, publicado en la revista *Communications of the ACM* (de la *Association for Computing Machinery*, ACM) en diciembre de 2021 después de varias revisiones, organiza las preguntas en siete secciones: **motivación, composición, proceso de recolección, preprocesamiento y etiquetado, usos, distribución y mantenimiento**. No es una norma que se cumpla o no: es una lista de preguntas pensada para que quien crea el conjunto y quien lo usa hablen de lo mismo.

Una hoja de datos es un texto para personas. La otra mitad es un formato que pueden leer las máquinas: **Croissant**, un formato de metadatos para conjuntos de datos de aprendizaje automático, creado en la comunidad de **MLCommons**. Es un archivo en JSON-LD (*JSON for Linked Data*, un formato de datos enlazados que se apoya en el vocabulario público schema.org) que describe el nombre, la licencia y los creadores del conjunto, sus archivos, cómo están estructurados los registros y los campos, y su semántica para aprendizaje automático, como las particiones de entrenamiento, validación y prueba. Con Croissant, las bibliotecas de aprendizaje automático pueden cargar un conjunto sin que cada persona escriba su propio código de lectura. La versión 1.0 salió en marzo de 2024; **a diciembre de 2026 la vigente es la 1.1**, publicada el 29 de enero de 2026, que agrega la procedencia con el modelo PROV-O (*Provenance Ontology*, ontología de procedencia) del W3C (*World Wide Web Consortium*, el organismo de estándares de la web) y una forma de expresar los permisos de uso, entre otras cosas. Existe además una extensión de documentación para IA responsable (RAI, *Responsible AI*, IA responsable).

*Diagrama: **Dos formas de documentar el mismo conjunto.** A la izquierda, la hoja de datos, para personas, con sus siete secciones. A la derecha, el archivo Croissant, para máquinas, con nombre, licencia, archivos, campos y particiones. Las dos apuntan al mismo conjunto de datos, abajo.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/15-datos-para-ia.html#15-diagrama-5))

Las dos cosas se complementan, y ninguna reemplaza al catálogo del capítulo 12: la hoja de datos y el archivo Croissant **se publican en el catálogo** junto al conjunto, con su dueño y su clasificación. En el tercer laboratorio completas la hoja de un conjunto de reclamos de clientes y ves qué riesgos quedan abiertos con cada sección sin completar.

> **Laboratorio interactivo: Ficha del conjunto de datos**
>
> Completa, sección por sección, la hoja de datos de un conjunto de reclamos de clientes de Alimentos Ejemplo. Cada clic en «Completar» cierra una sección: se muestra una respuesta de ejemplo y se quita un riesgo. La barra y la lectura dicen cuántas secciones faltan y qué riesgo sigue sin documentar.
>
> Se usa en la página: https://aaramirez.github.io/ciclo-de-vida-del-dato/15-datos-para-ia.html#15-lab-3

## Cuando un dato debe salir del modelo: supresión, reentrenamiento y desaprendizaje (*machine unlearning*)

Un cliente de Alimentos Ejemplo pide que se borren sus datos. El procedimiento del [capítulo 5](https://aaramirez.github.io/ciclo-de-vida-del-dato/05-archivo-retencion-eliminacion.html) (borrar en la fuente y en cascada en las copias, salvo lo que la ley obligue a guardar o esté en retención por litigio) cubre el CRM, el ERP y el almacén. Pero si ese cliente estaba en el conjunto con que se entrenó «Riesgo de abandono», su información **puede seguir dentro del modelo**, no como una fila que se pueda buscar, sino como una huella en sus parámetros.

*Diagrama: **Cuando un dato debe salir del modelo.** Pasos del 1 al 3: el cliente pide la supresión, se borra en la fuente y se borra en las copias. Paso 4, una pregunta: ¿estaba en el entrenamiento de algún modelo? Si no, solo se registra. Si sí, hay dos caminos: reentrenar sin él o aplicar desaprendizaje. En los dos se anota en el catálogo.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/15-datos-para-ia.html#15-diagrama-6))

Las opciones son tres, de la más simple a la más experimental:

- **Registrar y esperar el siguiente reentrenamiento**: el dato sale del conjunto hoy y el modelo se reentrena sin él en la próxima vuelta. Es lo más común y lo único que garantiza que el dato ya no influye. El cuidado es que debe haber un plazo definido y escrito.
- **Reentrenar ahora sin ese dato**: seguro, pero caro y lento si el modelo es grande.
- **Desaprendizaje de máquina** (*machine unlearning*): quitar la influencia de un dato sin reentrenar todo. Es un campo de investigación. Un trabajo conocido, «Machine Unlearning» de Bourtoule y otros (2019), propone entrenar por trozos de los datos para que quitar un dato obligue a rehacer solo un trozo, con ahorros de tiempo que los autores miden frente a reentrenar desde cero. Los métodos aproximados no dan la misma garantía que reentrenar, y qué garantía exige la ley es una pregunta para el área jurídica.

La conclusión de gobierno es de diseño: **si no sabes qué datos entraron a cada versión del modelo, no puedes cumplir una supresión**. Por eso se guarda, con cada versión del modelo, la versión del conjunto de entrenamiento (con su hoja de datos) y la lista de fuentes. Eso es linaje, y es la clave para no depender del desaprendizaje.

## Datos y agentes: el contexto, las bases de conocimiento y los permisos de acceso

Hasta aquí el dato **entrena** al modelo. Hay otro uso cada vez más común: el dato se le **entrega** al modelo en el momento de preguntar. Un asistente de IA que responde «¿cuántos clientes activos hay?» puede leer una base de conocimiento de la empresa (documentos, tablas, el glosario) y responder con lo que encuentra. Ahí el dato no entra a los parámetros: entra al **contexto** (*context*), el texto que el modelo lee para responder. Cómo se arma esa lectura, la búsqueda de lo relevante antes de preguntar (la técnica llamada RAG, *retrieval-augmented generation*) y cómo se organizan los agentes que usan herramientas están en [«Aplicaciones con IA»](https://aaramirez.github.io/aplicaciones-con-ia/); la plataforma de agentes de una empresa, en [«Plataforma agéntica empresarial»](https://aaramirez.github.io/plataforma-agentica-empresarial/).

Lo que toca a este curso es que **un agente lee con los permisos de alguien**, y que lo que lee puede ser más de lo que debía:

- Si el asistente puede leer una carpeta que incluye datos Confidenciales, cualquier persona que le pregunte puede, en principio, recibirlos. La clasificación del capítulo 13 tiene que viajar con el documento y respetarla quien recupera.
- Una base de conocimiento con definiciones contradictorias («cliente activo» en tres versiones) produce respuestas contradictorias. El glosario aprobado y el catálogo del capítulo 12 son la mejor base de conocimiento que una empresa puede darle a una IA.
- Lo que el agente lee y escribe debe quedar en un registro, con dueño. Esto es el ciclo de vida del dato de siempre, con un usuario nuevo.

El [capítulo 16](https://aaramirez.github.io/ciclo-de-vida-del-dato/16-tecnologia-del-gobierno.html) retoma este punto con las herramientas que lo hacen cumplir.

La idea clave: **Un modelo hereda el ciclo de vida de sus datos: si no se sabe de dónde vinieron, con qué derechos y con qué sesgos, no se puede responder por lo que el modelo hace.**

### Pruébate

- **Un modelo acierta 97 % en validación y 72 % en producción. ¿Qué sospechas primero?**
  Respuesta: Una fuga de información: alguna columna del futuro o algún cliente duplicado que quedó en entrenamiento y en validación. La partición debe revisarse antes de culpar al modelo.
- **¿Para qué sirve el conjunto de prueba y por qué se mira una sola vez?**
  Respuesta: Es la medida final y honesta del modelo. Si se mira varias veces y se ajusta el modelo mirándolo, deja de ser una prueba y se vuelve otro conjunto de validación.
- **¿Por qué un error medio de 10 % puede ser engañoso?**
  Respuesta: Porque el promedio esconde a los grupos con poca representación en el entrenamiento, que pueden tener un error mucho mayor. Se mide el error por grupo.
- **¿Un dato sintético es seguro por ser sintético?**
  Respuesta: No necesariamente: el generador puede copiar registros reales (en la práctica, los 500 sintéticos traen un nombre real tal cual y 3 coinciden en nombre, ciudad y contacto con un cliente real). Hereda la clasificación del real hasta que se pruebe lo contrario.
- **¿Qué diferencia hay entre una hoja de datos y un archivo Croissant?**
  Respuesta: La hoja de datos es un texto para personas, con siete secciones de preguntas (motivación, composición, recolección, preprocesamiento, usos, distribución y mantenimiento). Croissant es un archivo JSON-LD para máquinas que describe archivos, campos y particiones. Se complementan.
- **Un cliente pide borrar sus datos y estaban en el entrenamiento del modelo. ¿Qué haces?**
  Respuesta: Borrarlos en la fuente y las copias, anotar qué modelos los usaron (por eso se guarda la versión del conjunto) y sacarlos en el siguiente reentrenamiento, en un plazo escrito, o antes si el área jurídica lo pide.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **privacidad diferencial** (*differential privacy*) y qué promete exactamente sobre un dato individual?
   Pista: busca «differential privacy explicada para no técnicos».
2. ¿Qué licencias abiertas existen para datos (por ejemplo las de Creative Commons) y cuál prohíbe el uso comercial?
   Pista: busca «Creative Commons licencias CC BY NC SA qué significan».
3. ¿Qué es un **ataque de inferencia de pertenencia** (*membership inference attack*) y por qué le importa a quien entrena con datos personales?
   Pista: busca «membership inference attack machine learning».
4. ¿Qué es una **tarjeta de modelo** (*model card*) y en qué se parece a la hoja de datos?
   Pista: busca «model cards for model reporting».
5. ¿Qué mide una **matriz de confusión** y cómo se leen la precisión y la exhaustividad (*recall*) de un modelo?
   Pista: busca «matriz de confusión precision recall explicado».

### Para saber más

- [Gebru y otros: «Datasheets for Datasets» (inglés)](https://arxiv.org/abs/1803.09010) · artículo original
- [Croissant 1.1: especificación de MLCommons (inglés)](https://docs.mlcommons.org/croissant/docs/croissant-spec-1.1.html) · referencia
- [MLCommons: anuncio de Croissant 1.1 (inglés)](https://mlcommons.org/2026/02/croissant-1-1-standard/) · lectura
- [Repositorio de Croissant en GitHub (inglés)](https://github.com/mlcommons/croissant) · referencia
- [Bourtoule y otros: «Machine Unlearning» (inglés)](https://arxiv.org/abs/1912.03817) · artículo
- [«IA responsable»: ética y regulación de la IA](https://aaramirez.github.io/ia-responsable/) · curso hermano
- [«Aplicaciones con IA»: contexto, RAG y agentes](https://aaramirez.github.io/aplicaciones-con-ia/) · curso hermano
