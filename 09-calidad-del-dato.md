---
titulo: "Calidad del dato: dimensiones y reglas"
curso: "Ciclo de vida y gobierno del dato: de la captura a la eliminación"
posicion: "Capítulo 09 de 16"
url: https://aaramirez.github.io/ciclo-de-vida-del-dato/09-calidad-del-dato.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Calidad del dato: dimensiones y reglas

*Gabriela Ferreyra sabe que hay datos malos en la empresa, pero «malo» no se puede medir ni arreglar. Este capítulo le da el vocabulario: las seis dimensiones de la calidad del dato (exactitud, completitud, oportunidad, consistencia, unicidad y validez), la manera de convertir cada una en una regla que se puede ejecutar, y lo que dicen las normas ISO 8000 e ISO/IEC 25012. Harás dos laboratorios y una práctica de terminal que mide doce reglas sobre 200 clientes de Alimentos Ejemplo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ciclo-de-vida-del-dato/09-calidad-del-dato.html.

La directora financiera de **Alimentos Ejemplo**, **Valeria Saavedra**, presenta 200.000 clientes activos; la gerenta comercial, **Marcela Bustos**, 231.500. En el [capítulo 7](https://aaramirez.github.io/ciclo-de-vida-del-dato/07-roles-y-politicas.html) Gabriela nombró a los dueños y en el [8](https://aaramirez.github.io/ciclo-de-vida-del-dato/08-madurez-y-arranque.html) vio que la calidad y los procesos de cliente y proveedor estaban en lo más bajo. Falta lo esencial: ponerse de acuerdo en **qué significa que un dato sea bueno**. Este capítulo es el dueño de las **seis dimensiones** de la calidad; el 10 enseña a medirlas cada mes, el 11 a unificar clientes y el 12 a documentarlos. Una advertencia: la práctica de este capítulo tiene código (se corre desde la terminal); si no programas, lee el primer párrafo de la práctica y salta al laboratorio.

## La receta con ingredientes vencidos: un buen cocinero no arregla un mal insumo

Un cocinero excelente con tomates podridos hace una salsa mala. Y si le entregan sal en lugar de azúcar, el postre sale mal por mucha técnica que tenga. Casi todos los reclamos sobre «el informe está mal» tienen detrás un ingrediente malo, no un mal cocinero: el análisis estaba bien hecho, pero el dato de entrada no servía.

> **Imagínalo así.** La receta y sus ingredientes. Los datos son los ingredientes de cada decisión de la empresa. Un ingrediente puede estar vencido (desactualizado), faltar (incompleto), ser el equivocado (inexacto), venir repetido (duplicado) o estar en un envase que no corresponde (formato inválido). La **calidad del dato** (*data quality*) es el conjunto de propiedades que hacen que un dato sirva para la receta que se quiere cocinar.

Hay una consecuencia útil: la calidad **no se mejora arreglando los informes**, sino en el origen. En el [capítulo 3](https://aaramirez.github.io/ciclo-de-vida-del-dato/03-capturar-y-almacenar.html) viste que un formulario con validación evita errores que luego cuestan mucho más. Aquí aprendes a describir qué errores existen.

## Exactitud, completitud, oportunidad, consistencia, unicidad y validez: seis preguntas distintas

Decir «dato malo» mezcla problemas que se arreglan de maneras distintas. Las **dimensiones de la calidad** (*data quality dimensions*) son categorías que separan esos problemas. Hay muchas listas; este curso usa seis, siempre en este orden y con estos nombres. Cada una es una **pregunta**:

1. **Exactitud** (*accuracy*): ¿el dato dice la verdad? Es la que más cuesta verificar, porque exige comparar con la realidad. Ejemplo: un cliente figura «activo» pero su última compra fue en octubre de 2025.
2. **Completitud** (*completeness*): ¿está todo lo que hace falta? Ejemplo: 12 de 200 clientes de la muestra no tienen correo.
3. **Oportunidad** (*timeliness*): ¿está al día cuando se necesita? Ejemplo: 26 fichas no se actualizaron en más de un año.
4. **Consistencia** (*consistency*): ¿los datos se contradicen entre sí? Ejemplo: una ciudad del Norte aparece en la región Centro.
5. **Unicidad** (*uniqueness*): ¿cada cosa aparece una sola vez? Ejemplo: el mismo número fiscal en tres registros de un mismo supermercado.
6. **Validez** (*validity*): ¿tiene la forma permitida (formato, tipo, rango)? Ejemplo: la fecha «24/05/2022» donde se pide año-mes-día.

*Diagrama: **Las seis dimensiones, con su pregunta y un error real de la muestra.** Seis recuadros: exactitud (un cliente «activo» cuya última compra fue en octubre de 2025), completitud (12 de 200 clientes sin correo), oportunidad (26 fichas sin actualizar en más de un año), consistencia (una ciudad del Norte en la región Centro), unicidad (un número fiscal repetido en tres registros) y validez (la fecha «24/05/2022» donde se pide AAAA-MM-DD).* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/09-calidad-del-dato.html#09-diagrama-1))

La razón de separarlas es práctica: **cada dimensión tiene una causa y una cura distintas**. La completitud se arregla haciendo obligatorio el campo; la validez, con una lista o un formato; la unicidad, buscando antes de dar de alta; la oportunidad, con una fecha de revisión; la exactitud, comparando con otra fuente o con la realidad. Una regla que mezcla dos no dice qué arreglar.

Observa también que **los límites son borrosos**: la región «sur» en minúscula es un problema de validez para quien espera «Sur», pero se entiende perfectamente. Un límite de crédito de −5.000 es válido como número y no como crédito. En el laboratorio verás casos que parecen tocar dos dimensiones; la que cuenta es la de la regla que quieres comprobar.

> **Laboratorio interactivo: Seis dimensiones, una tabla**
>
> Diez errores reales de la muestra de 200 clientes de Alimentos Ejemplo, cada uno con su celda marcada. Elige qué dimensión viola (exactitud, completitud, oportunidad, consistencia, unicidad o validez). Después de elegir ves la respuesta con su razón, y la lectura te dice cuántos llevas acertados. Los botones numerados permiten saltar entre los diez casos y empezar de nuevo.
>
> Se usa en la página: https://aaramirez.github.io/ciclo-de-vida-del-dato/09-calidad-del-dato.html#09-lab-1

## Otras dimensiones y los estándares: ISO 8000 y el modelo de calidad de ISO/IEC 25012

Seis no son todas ni son «la» lista oficial. Para el Reino Unido, el centro de calidad de datos del gobierno (*Government Data Quality Hub*) recomienda seis dimensiones que define DAMA UK (la sección británica de DAMA, *Data Management Association*): exactitud, completitud, unicidad, consistencia, oportunidad (*timeliness*) y validez, según su [nota pública](https://www.gov.uk/government/news/meet-the-data-quality-dimensions). Son las mismas seis de este curso. La nota también advierte que una organización puede definir otras, y de hecho las listas de libros y proveedores llegan a diez o más. Algunas dimensiones que aparecen a menudo: la **credibilidad** (¿se confía en la fuente?), la **trazabilidad** (¿se sabe de dónde viene?), la **accesibilidad** (¿quien lo necesita puede llegar a él?) y la **precisión** (¿con cuántos decimales?).

Para ponerse de acuerdo con auditores, proveedores y reguladores hay dos familias de normas internacionales de la ISO (*International Organization for Standardization*, organización internacional de normalización). Una advertencia sobre la fuente: los textos de las normas ISO son de pago, así que lo que sigue se limita a lo que dicen las fichas públicas de sus comités; el texto completo de cada norma manda sobre este capítulo.

**ISO 8000** es una serie internacional de varias partes sobre calidad de datos. Según la ficha del comité que la desarrolla, la serie «provee el marco de un sistema de gestión de calidad centrado en los datos» (ver la [ficha del comité ISO/TC 184/SC 4](https://committee.iso.org/sites/tc184sc4/home/projects/published/published-data-quality.html)). Dicho en simple: ISO 8000 habla de cómo **organizar** la gestión de la calidad de los datos; qué parte cubre cada una de sus partes se consulta en el catálogo de ISO.

**ISO/IEC 25012:2008** es el modelo de calidad de datos de la familia SQuaRE (*Systems and software Quality Requirements and Evaluation*, requisitos y evaluación de calidad de sistemas y software; ver la [ficha de la familia ISO/IEC 25000](https://committee.iso.org/sites/jtc1sc7/home/projects/flagship-standards/iso-25000-square-series.html)). Describe un modelo general para datos guardados en forma estructurada en un sistema informático, y agrupa los atributos de calidad en **quince características** vistas desde dos ángulos: las **inherentes** (propias del dato) y las **dependientes del sistema** (que se ven al guardar y servir el dato). Los nombres de las quince características, según la literatura que describe la norma, son los de la figura.

*Diagrama: **Las quince características de ISO/IEC 25012 y las seis dimensiones del curso.** Tres columnas: cinco características inherentes (exactitud, completitud, consistencia, credibilidad, actualidad), siete inherentes y del sistema (accesibilidad, conformidad, confidencialidad, eficiencia, precisión, trazabilidad, comprensibilidad) y tres del sistema (disponibilidad, portabilidad, recuperabilidad). Debajo, la correspondencia: exactitud, completitud, consistencia y oportunidad (actualidad) tienen su característica; la validez se parece a la exactitud sintáctica y a la conformidad; la unicidad no tiene característica propia.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/09-calidad-del-dato.html#09-diagrama-4))

La comparación enseña algo: la norma **no nombra la unicidad** como característica aparte, mientras que casi toda lista práctica de calidad sí; y trae características de seguridad (confidencialidad) y de operación (disponibilidad, recuperabilidad) que en este curso se tratan en otros capítulos (el 3 y el 13). La conclusión práctica: las seis dimensiones sirven para **medir** cada día, y la norma para **ponerse de acuerdo** cuando hay un contrato o una auditoría de por medio. Si tu empresa tiene que decir «cumplimos ISO/IEC 25012», necesita el texto de la norma, no este capítulo.

## De la dimensión a la regla: formato, rango, obligatoriedad, referencia y reglas entre campos

Una dimensión es una pregunta; para contestarla hace falta una **regla de calidad** (*data quality rule*): una condición escrita que un registro cumple o no cumple, y que se puede ejecutar sola. Lo que no se puede ejecutar no es una regla, es una intención. «Los correos deben ser buenos» no es una regla; «el correo no está vacío y tiene la forma algo@algo.letras» sí.

*Diagrama: **De la dimensión a la regla.** Cinco pasos de izquierda a derecha: dimensión, pregunta, regla, tipo y resultado. Ejemplo uno: completitud, «¿todo cliente tiene correo?», regla `correo_obligatorio`, tipo obligatorio, 12 fallas en 200 registros: 94,0 %, rojo. Ejemplo dos: validez, «¿el teléfono tiene el formato?», regla `telefono_formato` con el patrón 555-NNN-NNNN, 8 fallas, 96,0 %, ámbar. Abajo, qué hace bien escrita a una regla.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/09-calidad-del-dato.html#09-diagrama-2))

Las reglas vienen en pocos **tipos**, que se combinan hasta cubrir casi todo:

- **Obligatoriedad**: el campo no puede estar vacío. Sirve a la completitud.
- **Formato**: el valor sigue un patrón (un teléfono 555-NNN-NNNN, un correo, una fecha AAAA-MM-DD). Sirve a la validez.
- **Referencia o lista**: el valor está entre los permitidos (la región es Norte, Centro o Sur). Sirve a la validez.
- **Rango**: el valor está entre un mínimo y un máximo (el límite de crédito va de 0 a 200.000). Sirve a la validez.
- **Entre campos**: dos campos del mismo registro concuerdan (la ciudad pertenece a su región; un cliente «activo» compró en los últimos 365 días). Sirve a la consistencia y a la exactitud.
- **Unicidad**: el valor no se repite en la tabla (el número fiscal es único). Sirve a la unicidad.

*Diagrama: **Seis tipos de regla del archivo `reglas-ejemplo.yml`.** Obligatoriedad (`correo_obligatorio`, 12 fallas), formato (`telefono_formato`, 8), lista de referencia (`region_valida`, 8), rango (`limite_credito_rango`, 3), entre campos (`ciudad_de_su_region`, 5) y unicidad (`numero_fiscal_unico`, 53). Los números son las fallas sobre los 200 clientes de la muestra.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/09-calidad-del-dato.html#09-diagrama-3))

En el proyecto del curso, las reglas se escriben en un archivo de texto (formato YAML, *YAML Ain't Markup Language*, un formato simple de listas con sangría). Así se ve la regla de correo obligatorio y la de región válida:

```
- regla: correo_obligatorio
  columna: correo
  dimension: completitud
  tipo: obligatorio

- regla: region_valida
  columna: region
  dimension: validez
  tipo: lista
  valores: [Norte, Centro, Sur]
```

Las reglas pueden ser demasiado **estrictas** (rechazan datos buenos y generan falsas alarmas) o demasiado **flojas** (dejan pasar datos malos y dan falsa tranquilidad). Un ejemplo del propio curso: la regla `correo_formato` solo pide «algo@algo.letras» y por eso deja pasar cuatro correos que terminan en `.con`. Endurecerla (solo `.com`, `.net`, `.org`, `.test`) los atraparía, pero rechazaría correos legítimos de otros dominios. Encontrar el punto medio es un trabajo del *data steward* (responsable del significado y la calidad del dato) con el dueño del dato (*data owner*, quien responde por él), y se hace con datos, no con intuición. Pruébalo.

> **Laboratorio interactivo: Constructor de reglas**
>
> Activa reglas sobre 14 clientes reales de la muestra: obligatoriedad y formato del correo, formato del teléfono, región válida, rango del límite de crédito y formato de la fecha. Cambia sus parámetros (la versión floja o estricta del correo, mayúsculas de la región, el mínimo y el máximo del rango) y mira qué registros se marcan y cuántos pasan cada regla, con su semáforo. No hay un editor libre: las reglas son las que el curso fija. La lectura explica cuándo una regla es demasiado floja o demasiado estricta.
>
> Se usa en la página: https://aaramirez.github.io/ciclo-de-vida-del-dato/09-calidad-del-dato.html#09-lab-2

La **dimensión de una regla es una decisión de diseño**, no un hecho de la naturaleza. `numero_fiscal_formato` (once dígitos) es validez; `numero_fiscal_unico` es unicidad; las dos miran el mismo campo. Lo importante es que cada regla lleve su dimensión escrita, para que el tablero del capítulo 10 pueda sumar por dimensión.

## Calidad para qué: «apto para el uso» y por qué el mismo dato puede ser bueno para una cosa y malo para otra

La definición clásica de calidad del dato es **«apto para el uso»** (*fit for purpose*): un dato es bueno si sirve para la decisión que se toma con él. Eso explica algo que desconcierta: el mismo dato puede ser bueno para una cosa y malo para otra.

| Uso | Qué exige del dato «teléfono del cliente» |
|---|---|
| Facturar | No importa: la factura usa el número fiscal y la dirección |
| Llamada de un vendedor | Completo, con formato válido y actualizado en el último año |
| Campaña de mensajes (Andrea Salas, de mercadeo) | Válido y sin duplicados, para no escribirle dos veces al mismo cliente |
| Modelo de riesgo de abandono | Cantidad de clientes sin teléfono (completitud) como señal, no como error |

Por eso las reglas se escriben **desde el uso**: primero se pregunta para qué se usa el dato y qué pasa si falla, y de ahí se eligen dimensión y umbral. Una consecuencia práctica: no se exige 100 % a todo. El semáforo del ejemplo es verde desde 98 %, ámbar de 95 % a menos de 98 % y rojo por debajo de 95 %, y cada dueño puede fijar uno más exigente para los campos que le duelen. La dimensión que más pesa también depende del uso: para una auditoría, la trazabilidad; para un tablero, la oportunidad y la consistencia.

## Perfilado de datos: conocer los datos antes de decidir las reglas

No se escriben reglas a ciegas. Primero se **perfila**. El **perfilado de datos** (*data profiling*) es mirar los datos tal como están y resumirlos: cuántos registros hay, cuántos valores vacíos tiene cada columna, cuántos valores distintos, cuál es el más común. Es como abrir la despensa y contar antes de planear el menú.

El perfil de las 17 columnas de la tabla de clientes de la muestra ya cuenta una historia: 200 registros que vienen de cuatro sistemas (el CRM, *Customer Relationship Management*, el sistema de clientes de Comercial, 78; el ERP, *Enterprise Resource Planning*, planificación de recursos de la empresa, 102; el punto de venta, 10; y la web, 10), pero solo **160 clientes distintos** (40 registros son duplicados); el correo está vacío en 12, el teléfono en 8 y el número fiscal en 13; la columna `region` tiene 7 valores distintos, cuando solo debería tener 3 (Norte, Centro, Sur, más «centro», «norte», «sur» y «Nrte»); y `notas` está vacía en el 95,5 %. Cada observación sugiere una regla: la región, una lista; el número fiscal, formato y unicidad; las notas, probablemente ninguna.

*Diagrama: **El resultado de medir las 12 reglas sobre los 200 clientes.** Barras horizontales con las fallas por dimensión: unicidad 53 (35,8 %), validez 34 (23,0 %), oportunidad 26 (17,6 %), completitud 20 (13,5 %), exactitud 10 (6,8 %) y consistencia 5 (3,4 %). Abajo, el total: 105 de 200 registros (52,5 %) tienen al menos una falla, con la nota de que la regla del correo es floja a propósito.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/09-calidad-del-dato.html#09-diagrama-5))

### Práctica (en la terminal): Mide las 12 reglas de calidad sobre 200 clientes

**Esta sección tiene código; si no programas, lee este primer párrafo y salta al laboratorio:** la práctica corre un programa que mide doce reglas de calidad sobre una tabla de 200 clientes de Alimentos Ejemplo y muestra qué dimensión concentra más fallas. Necesitas el proyecto `cvd-ejemplo` descargado; cómo hacerlo está en el [capítulo 1](https://aaramirez.github.io/ciclo-de-vida-del-dato/01-el-dato-como-activo.html) y en el `README.md` del proyecto. Abre una terminal en la carpeta `cvd-ejemplo` y corre:

```
# Windows (PowerShell)
python -m cvd perfil clientes-ejemplo.csv --reglas reglas-ejemplo.yml

# macOS y Linux
python3 -m cvd perfil clientes-ejemplo.csv --reglas reglas-ejemplo.yml
```

Debes ver el perfil de las 17 columnas, seguido de las doce reglas y de un resumen por dimensión. Esta es la salida real del 17 de diciembre de 2026:

```
Archivo: clientes-ejemplo.csv   Registros: 200   Columnas: 17
Sistemas de origen: CRM 78, ERP 102, POS 10, WEB 10

columna         vacíos  % vacíos  distintos  valor más común               veces
--------------  ------  --------  ---------  ----------------------------  -----
id_registro     0       0,0 %     200        R001                          1
sistema         0       0,0 %     4          ERP                           102
nombre          0       0,0 %     187        Bodega El Trébol              3
numero_fiscal   13      6,5 %     157        42034076415                   3
correo          12      6,0 %     157        contacto@santarosa134.test    3
telefono        8       4,0 %     158        555-050-9938                  4
contacto        0       0,0 %     12         Óscar Vidal                   25
direccion       0       0,0 %     159        Calle 33 #251                 4
ciudad          0       0,0 %     6          Altamira                      37
region          0       0,0 %     7          Centro                        67
segmento        0       0,0 %     5          Tienda de barrio              114
fecha_alta      0       0,0 %     156        2025-02-26                    4
ultima_compra   0       0,0 %     139        2026-11-26                    4
estado          0       0,0 %     2          activo                        178
limite_credito  0       0,0 %     14         10000                         28
actualizado     0       0,0 %     153        2026-07-20                    4
notas           191     95,5 %    5          Dueña: Sra. Pérez, celular 5  2

Reglas: reglas-ejemplo.yml (12 reglas)
regla                     dimensión     fallas  cumple  ejemplos
------------------------  ------------  ------  ------  ------------------------
correo_obligatorio        completitud   12      94,0 %  R036, R050, R059, R063 …
correo_formato            validez       6       97,0 %  R004, R037, R091, R092 …
telefono_obligatorio      completitud   8       96,0 %  R012, R014, R046, R108 …
telefono_formato          validez       8       96,0 %  R023, R034, R063, R074 …
numero_fiscal_formato     validez       3       98,5 %  R003, R110, R123
numero_fiscal_unico       unicidad      53      73,5 %  R002, R008, R009, R013 …
region_valida             validez       8       96,0 %  R010, R016, R031, R068 …
ciudad_de_su_region       consistencia  5       97,5 %  R013, R090, R161, R163 …
fecha_alta_iso            validez       6       97,0 %  R001, R006, R054, R097 …
activo_compro_en_el_anio  exactitud     10      95,0 %  R007, R011, R020, R087 …
limite_credito_rango      validez       3       98,5 %  R005, R019, R146
actualizado_en_el_anio    oportunidad   26      87,0 %  R014, R023, R030, R038 …

dimensión     fallas  % del total
------------  ------  -----------
unicidad      53      35,8 %
validez       34      23,0 %
oportunidad   26      17,6 %
completitud   20      13,5 %
exactitud     10      6,8 %
consistencia  5       3,4 %

Registros con al menos una falla: 105 de 200 (52,5 %)
```

Para ver el contenido de las reglas, ábrelas con tu editor de texto (`datos/reglas-ejemplo.yml`).

**Qué observar:** (1) qué dimensión concentra más fallas (unicidad, con 53, porque los duplicados comparten número fiscal) y cuántas de esas fallas se arreglarían con un solo trabajo de deduplicación (capítulo 11); (2) que `correo_formato` marca 6 fallas, pero otros 4 correos terminados en `.con` pasan sin que ninguna regla los vea: es la regla demasiado floja; (3) qué regla sería demasiado estricta si la endurecieras (por ejemplo, `telefono_formato` exige el patrón 555-NNN-NNNN y marca como fallas los teléfonos escritos sin guiones, aunque el número esté completo); (4) que **105 de 200 registros (52,5 %) tienen al menos una falla**, aunque la regla que más falla toca 53: un mismo registro suma varias. La muestra tiene más problemas a propósito: no extrapoles sus porcentajes a toda la empresa (los 231.500 clientes del CRM son otra cosa).

Aquí aparece lo que hace útil un perfil: **te dice qué reglas vale la pena escribir y cuáles son ruido**. El capítulo 10 convierte las reglas en indicadores de un tablero sintético de cinco dominios.

## Reglas con IA: sugerir reglas, detectar anomalías y limpiar con modelos, con sus riesgos

Los modelos de inteligencia artificial (IA, *artificial intelligence*) entran en la calidad del dato de tres maneras:

- **Sugerir reglas.** A partir de un perfil, un modelo propone reglas («la región debería ser Norte, Centro o Sur»). Ahorra tiempo al *steward*, pero puede sugerir reglas que no corresponden al negocio (por ejemplo, exigir 555 en el teléfono por mirar solo la muestra). Un humano debe aceptar o rechazar cada una. En el capítulo 16 hay un laboratorio sobre eso.
- **Detectar anomalías.** Un modelo estadístico marca valores que se alejan de lo habitual: un límite de crédito de 9.999.999 cuando casi todos están por debajo de 200.000. Detecta lo que no se anticipó con una regla, pero no sabe si es un error o un caso raro legítimo.
- **Limpiar con modelos.** Corregir «Nrte» a «Norte», unificar «Cdad. J. José» con «Tienda Don José» o completar una dirección. Funciona bien en lo repetitivo y mal en lo ambiguo, y **un modelo puede corregir con seguridad algo que es falso**: inventa un teléfono verosímil. La regla de oro es que cada corrección automática deje rastro (qué se cambió, por qué y quién lo aprobó), para poder revertirla.

El riesgo común es la **falsa confianza**: un dato «limpiado por IA» parece mejor y puede ser peor, porque el error ahora es verosímil. Para la calidad, la IA es una ayudante que propone, no la que decide.

## Dónde viven las reglas hoy

Las reglas se ejecutan en varios lugares, de más cercano al origen a más lejano:

- En el **ERP, el CRM y los formularios** (validaciones y listas cerradas): cada regla evita que el error entre.
- En el **almacén de datos** (*data warehouse*), con pruebas que corren en cada carga, como las pruebas de dbt (una herramienta de transformación de datos con pruebas incluidas).
- Con herramientas de calidad como **Great Expectations** (biblioteca de código abierto en Python, que verás en el capítulo 10), **Soda** o las funciones de calidad de los catálogos y las plataformas comerciales (Collibra, Informatica, Microsoft Purview).

El capítulo 16 compara estas familias. Para todas, el principio es el mismo que en la práctica: una regla con nombre, columna, dimensión y tipo, que devuelve la lista de registros que fallan.

> **Un caso real.** Un patrón que se repite en muchas empresas, contado de forma genérica: al consolidar los clientes de varios sistemas, la dimensión con más fallas suele ser la unicidad (clientes repetidos), pero la que más reclamos causa puede ser la oportunidad, por ejemplo direcciones de entrega desactualizadas. Los equipos que miden primero el uso (qué reclamo cuesta más) y no solo el número de fallas corrigen antes lo que duele. La lección: el número de fallas dice qué es más frecuente; el uso dice qué importa.

La idea clave: **Calidad no es perfección: es que el dato sirva para la decisión que se toma con él, y eso se escribe como reglas que se pueden verificar.**

### Pruébate

- **Un cliente figura «activo» pero su última compra fue hace dos años. ¿Qué dimensión viola y cómo se detectaría?**
  Respuesta: Exactitud: el dato no refleja la realidad. Se detecta con una regla entre campos que compara el estado con la fecha de la última compra (activo solo si compró en los últimos 365 días).
- **El número fiscal 42034076415 aparece en tres registros del mismo supermercado. ¿Qué dimensión es y por qué cada registro por sí solo parece correcto?**
  Respuesta: Unicidad. Cada registro tiene un número válido; el problema aparece al comparar los registros entre sí: es el mismo cliente guardado tres veces.
- **¿Por qué la regla `correo_formato` del curso se considera floja?**
  Respuesta: Porque solo pide la forma algo@algo.letras y deja pasar correos terminados en «.con», que no son válidos. Una regla floja da falsa tranquilidad.
- **¿Qué diferencia hay entre ISO 8000 e ISO/IEC 25012?**
  Respuesta: ISO 8000 es una serie sobre el marco de un sistema de gestión de la calidad centrado en los datos; ISO/IEC 25012 es un modelo que lista quince características de calidad de datos estructurados. La primera habla de gestión; la segunda, de qué se mide.
- **¿Qué significa que la calidad es «apta para el uso»?**
  Respuesta: Que un dato es bueno si sirve para la decisión que se toma con él: el mismo teléfono puede ser irrelevante para facturar y crítico para una llamada de ventas, así que las reglas y los umbrales se fijan desde el uso.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una **expresión regular** (*regular expression*) y cómo se escribe el patrón de un teléfono?
   Pista: busca «expresiones regulares para principiantes» y prueba un patrón en un sitio como regex101.com.
2. ¿Qué es el **formato ISO 8601** para fechas y por qué se prefiere AAAA-MM-DD?
   Pista: busca «ISO 8601 fechas formato» y piensa en cómo se ordenan las fechas escritas así.
3. ¿Qué es un **valor atípico** (*outlier*) y cómo se detecta con estadística sencilla?
   Pista: busca «outliers detección rango intercuartil».
4. ¿Qué diferencia hay entre **medir** la calidad y **mejorarla**, y por qué las dos hacen falta?
   Pista: busca «data quality management cycle».

### Para saber más

- [Gobierno del Reino Unido: las seis dimensiones de la calidad del dato (inglés)](https://www.gov.uk/government/news/meet-the-data-quality-dimensions) · referencia
- [Comité ISO/TC 184/SC 4: la serie ISO 8000 de calidad de datos (inglés)](https://committee.iso.org/sites/tc184sc4/home/projects/published/published-data-quality.html) · referencia
- [Comité ISO/IEC JTC 1/SC 7: la familia SQuaRE (ISO/IEC 25000), con ISO/IEC 25012 (inglés)](https://committee.iso.org/sites/jtc1sc7/home/projects/flagship-standards/iso-25000-square-series.html) · referencia
- [DAMA International: el DMBOK (inglés)](https://dama.org/learning-resources/dama-data-management-body-of-knowledge-dmbok/) · referencia
- [Curso «Ingeniería de datos»: pruebas de datos en los pipelines](https://aaramirez.github.io/ingenieria-de-datos/) · curso hermano
