---
titulo: "Datos maestros y de referencia: el cliente único y el producto único"
curso: "Ciclo de vida y gobierno del dato: de la captura a la eliminación"
posicion: "Capítulo 11 de 16"
url: https://aaramirez.github.io/ciclo-de-vida-del-dato/11-datos-maestros.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Datos maestros y de referencia: el cliente único y el producto único

*El CRM de Alimentos Ejemplo tiene 18.900 clientes repetidos, y Sebastián Prieto descubrió que «Envases del Litoral» está dado de alta cuatro veces. Gabriela Ferreyra necesita un cliente, un proveedor y un producto únicos. Este capítulo explica qué son los datos maestros, cómo una máquina decide que «Tienda Don José» y «Don José SA» son el mismo cliente, qué valor gana cuando los sistemas discrepan y qué estilos de arquitectura existen.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ciclo-de-vida-del-dato/11-datos-maestros.html.

**Gabriela Ferreyra**, jefa de datos y gobierno del dato de **Alimentos Ejemplo**, acaba de leer el Pareto del [capítulo 10](https://aaramirez.github.io/ciclo-de-vida-del-dato/10-medir-la-calidad.html): la segunda causa de fallas, con 1.200 casos en noviembre, es «cliente dado de alta otra vez en vez de buscarlo». Mientras tanto, **Sebastián Prieto**, gerente de compras, le muestra algo parecido en su dominio: el proveedor «Envases del Litoral» aparece con cuatro códigos, PRV-0142, PRV-0877, PRV-1290 y PRV-1533, uno por cada sede de compras. El maestro de proveedores tiene 1.240 registros y solo 1.104 proveedores reales: 136 duplicados, una unicidad de 89,0 %. Este capítulo trata de cómo unificar eso, y es la clave del problema de los 231.500 contra 200.000 clientes activos: 18.900 de la diferencia son registros duplicados en el CRM (*Customer Relationship Management*, gestión de la relación con clientes), el sistema de los vendedores. Todo el ejemplo es sintético. Las prácticas usan el proyecto `cvd-ejemplo` (cómo descargarlo está en el [capítulo 1](https://aaramirez.github.io/ciclo-de-vida-del-dato/01-el-dato-como-activo.html)).

## El mismo cliente con cuatro nombres: Tienda Don José, Tienda «Don José», Cdad. J. José y Don José SA

Piensa en la libreta de direcciones de tu teléfono. Un amigo está guardado como «Pedro», otro contacto como «Pedro P.» y un tercero como «Pedro (trabajo)»: son la misma persona, con tres teléfonos distintos. El día que quieres llamarlo, no sabes cuál es el bueno; el día que quieres saber cuántos amigos tienes, cuentas tres. Una empresa tiene exactamente ese problema, multiplicado por cientos de miles.

En el archivo `clientes-ejemplo.csv` hay una tienda de barrio que cuatro sistemas (el CRM, la tienda en línea, el ERP, *Enterprise Resource Planning*, planificación de recursos de la empresa, y el punto de venta) guardan así:

| Sistema | Código | Nombre | Número fiscal | Ciudad |
|---|---|---|---|---|
| CRM | R154 | Tienda «Don José» | (vacío) | Villa Central |
| Tienda en línea | R163 | Don José SA | 46028837555 | Valle Hondo |
| ERP | R189 | Tienda Don José | 46028837555 | Villa Central |
| Punto de venta | R198 | Cdad. J. José | 46028837555 | Villa Central |

Para una persona es obvio: mismo teléfono (555-050-9938), mismo contacto, la misma dirección. Para un sistema son cuatro clientes. Si Marcela Bustos cuenta clientes en el CRM, cuenta uno; si el tablero de **Tomás Quintero** cuenta clientes con factura, cuenta otro; y cuando Valeria pregunta por qué no coinciden, nadie sabe. Cada sistema tiene su razón: el ERP necesita el nombre legal para facturar, el CRM el nombre con que lo conoce el vendedor, la tienda en línea lo que escribió quien compró y el punto de venta lo que tecleó el cajero con prisa.

> **Imagínalo así.** La libreta de direcciones con el mismo amigo cuatro veces. Unificar no es borrar tres entradas al azar: es decidir que son la misma persona, quedarse con el mejor teléfono, el mejor nombre y la mejor dirección de las cuatro y, sobre todo, anotar en la entrada final de dónde salió cada cosa, por si hace falta deshacerlo. Eso es lo que hace un sistema de datos maestros.

*Diagrama: **Cuatro caras, un cliente.** A la izquierda, los cuatro registros de «Don José» en sus sistemas, con su código y su defecto principal (el del CRM no tiene número fiscal, el de la tienda en línea tiene otra ciudad, el del ERP está completo y el del punto de venta tiene otro correo). Todas las flechas entran a un paso de comparar y decidir, y de ahí sale a la derecha el **registro de oro** (*golden record*), un solo cliente, con el nombre «Tienda Don José», el número fiscal completo, una ciudad coherente con su región, un correo válido y la lista de los cuatro registros de los que viene. El número fiscal del ejemplo es ficticio.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/11-datos-maestros.html#11-diagrama-1))

## Datos maestros, de referencia y transaccionales: tres familias con tres ritmos de cambio

No todos los datos de una empresa son iguales, y no deberían gobernarse igual. Se distinguen tres familias por **qué describen** y **cada cuánto cambian**:

- Los **datos maestros** (*master data*) son las «cosas» del negocio sobre las que se hacen las operaciones: clientes, productos, proveedores, empleados y ubicaciones. Cambian despacio (un cliente nuevo, una dirección que se actualiza) pero muchos sistemas los usan. Alimentos Ejemplo tiene unos 200.000 clientes activos, 4.200 productos en el tablero de calidad y 1.104 proveedores reales.
- Los **datos de referencia** (*reference data*) son listas cortas y estables que otros datos usan para clasificarse: países, monedas, unidades de medida, regiones («Norte, Centro, Sur»), estados de un pedido, tipos de cliente. Cambian casi nunca, y cuando cambian es un evento (un país nuevo, una moneda que desaparece).
- Los **datos transaccionales** (*transactional data*) registran lo que **ocurre**: un pedido, una factura, una lectura de sensor. Son muchísimos y cambian a cada momento. En noviembre de 2026, Alimentos Ejemplo registró 83.300 pedidos.

La relación entre las tres es la que explica por qué los maestros importan tanto. Un pedido (transaccional) dice «el cliente X compró el producto Y en la región Norte»: X e Y son maestros y «Norte» es de referencia. Si X está duplicado, el mismo cliente aparece partido en dos y se pierde su historia completa; si «Norte» se escribe de cuatro maneras, el informe por región suma mal. Un error en un dato transaccional afecta a un pedido; un error en un dato maestro afecta a todos los pedidos que lo mencionan.

*Diagrama: **Tres familias de datos, tres ritmos.** Tres columnas de izquierda a derecha, de lo que menos cambia a lo que más: datos de referencia (países, monedas, unidades y regiones), datos maestros (cliente, producto, proveedor y empleado; unos 200.000 clientes activos) y datos transaccionales (pedidos, facturas y lecturas de sensores; 83.300 pedidos en noviembre). Una flecha de abajo indica de «poco volumen, muy estable» a «mucho volumen, siempre en movimiento», y una nota señala que el gestor de datos maestros cuida la columna del medio, porque sus errores se repiten en todas las transacciones.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/11-datos-maestros.html#11-diagrama-2))

## MDM (*Master Data Management*, gestión de datos maestros): objetivos y dominios típicos

La **gestión de datos maestros** (MDM, *Master Data Management*) es el conjunto de personas, procesos y herramientas que mantienen **una versión única, confiable y compartida** de los datos maestros de la empresa. Es una de las once áreas de conocimiento de la rueda de DAMA (el [capítulo 6](https://aaramirez.github.io/ciclo-de-vida-del-dato/06-dama-dmbok.html) la presenta) y busca cuatro cosas:

1. **Una sola versión** de cada cliente, producto o proveedor, aunque muchos sistemas lo guarden.
2. **Una definición compartida**: qué es un «cliente» (¿incluye a los prospectos?, ¿a los que dejaron de comprar?). Esa definición es del glosario, y el [capítulo 12](https://aaramirez.github.io/ciclo-de-vida-del-dato/12-metadatos-catalogo-linaje.html) la fija.
3. **Calidad**: que los atributos del maestro cumplan las reglas del [capítulo 9](https://aaramirez.github.io/ciclo-de-vida-del-dato/09-calidad-del-dato.html).
4. **Responsables**: un dueño del dominio y un *data steward* que resuelven los casos dudosos. En Alimentos Ejemplo, **Marcela Bustos** es dueña del dominio cliente y **Diana Cuevas**, *data steward* (responsable del significado y la calidad del dato) de cliente y proveedor; **Sebastián Prieto** es dueño de proveedor y **Federico Lagos**, director de operaciones, de producto.

Los **dominios típicos** de MDM son cliente (a veces llamado «parte» cuando agrupa clientes, proveedores y socios), producto, proveedor, empleado y ubicación. Se empieza por el que más duele. En Alimentos Ejemplo ya está medido: cliente tiene el 90,6 % de unicidad y proveedor, 89,0 %. Son los dos dominios en rojo del tablero del capítulo 10.

> **En la práctica.** El MDM es una categoría de producto con muchos nombres. **Informatica MDM**, **Reltio**, **Profisee**, **Stibo Systems** y **SAP Master Data Governance** son ejemplos comerciales del mercado; los grandes proveedores de nube y de ERP ofrecen módulos propios, y existen bibliotecas abiertas de enlace de registros como **Splink** y **Dedupe** que sirven para aprender y para empezar. Este curso los nombra solo como ejemplos; el capítulo [16](https://aaramirez.github.io/ciclo-de-vida-del-dato/16-tecnologia-del-gobierno.html) compara las familias de herramientas y los criterios para elegir. Un MDM no es un archivo: es un sistema con reglas, un flujo de revisión para el *steward* y una historia de cada fusión.

## Deduplicación y resolución de entidades (*entity resolution*): normalizar, comparar, puntuar y decidir

La **deduplicación** (*deduplication*) encuentra registros repetidos dentro de una misma tabla. La **resolución de entidades** (*entity resolution*, también llamada enlace de registros o *record linkage*) es la versión general: decide qué registros, de uno o de varios sistemas, hablan de la misma cosa del mundo real. Se hace en cuatro pasos, que son los mismos en una hoja de cálculo, en un script de Python o en un producto comercial:

1. **Normalizar**: dejar los datos en una forma comparable. Minúsculas, sin tildes ni signos, sin formas jurídicas («S.A.», «SA»), con las abreviaturas expandidas («Abarr.» pasa a «abarrotes»). «Tienda Don José» queda como `tienda don jose` y «Don José SA», como `don jose`.
2. **Comparar**: medir qué tan parecidos son dos registros, campo por campo. Nombre contra nombre, teléfono contra teléfono, número fiscal contra número fiscal.
3. **Puntuar**: combinar las comparaciones en un número, el **puntaje de similitud** (*similarity score*), de 0 (nada que ver) a 1 (idénticos). Una coincidencia de número fiscal pesa mucho más que una coincidencia de ciudad.
4. **Decidir**: contra un **umbral** (*threshold*). Sobre él, se fusionan; debajo, no. Los sistemas reales usan dos umbrales y una franja intermedia que revisa una persona.

El proyecto de ejemplo lo hace con una regla simple y legible, y por eso ayuda a aprender. El puntaje de un par parte del parecido de los nombres normalizados; si los dos registros tienen número fiscal y es **igual**, sube a la mitad entre ese parecido y 1; si es **distinto**, baja un 20 %; y si comparten teléfono, suma 0,05. Con «Tienda Don José» y «Don José SA»: los nombres normalizados se parecen 0,696; el número fiscal coincide, y (0,696 + 1) / 2 da 0,848; el teléfono coincide, y suma 0,05, lo que da **0,898**. Contra un umbral de 0,85 se fusionan; contra uno de 0,90, no.

*Diagrama: **Normalizar, comparar, puntuar y decidir.** Cuatro cajas en fila con el par de ejemplo «Tienda Don José» y «Don José SA»: 1) normalizar (`tienda don jose` y `don jose`), 2) comparar los nombres (0,696), 3) puntuar (con número fiscal igual, (0,696 + 1) / 2 = 0,848; con teléfono igual, + 0,05 = 0,898) y 4) decidir (0,898 supera el umbral 0,85 y se fusionan; contra 0,90 no). Abajo, la regla de las tres zonas de un MDM real: debajo de 0,70 son distintos, entre 0,70 y 0,90 va a revisión humana, y desde 0,90 se fusionan solos; el par de ejemplo cae justo en la franja de revisión.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/11-datos-maestros.html#11-diagrama-3))

Esta misma lógica explica un problema de escala. Comparar todos contra todos son `n × (n − 1) / 2` pares: en la muestra de 200 clientes, 19.900; en los 231.500 registros del CRM, unos **26.800 millones**. No se hace así: se **bloquea** (*blocking*), es decir, solo se comparan registros que comparten algo (la región, las dos primeras letras del nombre, el teléfono). Es una de las ideas que más separan una demostración de un sistema real.

## Coincidencia exacta, difusa y probabilística: distancia de edición, fonética y umbrales

Hay tres maneras de decidir si dos textos coinciden:

- **Coincidencia exacta** (*exact match*): idénticos, letra por letra. Es rápida y no tiene falsos positivos si el campo identifica de verdad, como el número fiscal (en un nombre sí los hay: dos tiendas distintas pueden llamarse «Tienda San Martín»), pero deja pasar «Comrcial La Unión» y «Comercial La Unión». Funciona bien con identificadores como el número fiscal, y mal con nombres. - **Coincidencia difusa** (*fuzzy match*): tolera diferencias y devuelve un grado de parecido. Dos familias de técnicas: - La **distancia de edición** (*edit distance*, de Levenshtein) cuenta cuántas inserciones, borrados o cambios de letra hacen falta para convertir un texto en otro: «Briss» a «Brisas» es una inserción. Variantes como **Jaro-Winkler** pesan más los primeros caracteres. El proyecto usa el `SequenceMatcher` de la biblioteca estándar de Python, que da un parecido de 0 a 1 con otra técnica de comparación de textos (coincidencia de subcadenas comunes). - La **comparación fonética** (*phonetic matching*), como **Soundex**, que reduce cada palabra a un código por su sonido, para encontrar «Pérez» y «Peres». Se diseñó para el inglés, así que en español hay que usarla con cuidado. - **Coincidencia probabilística** (*probabilistic matching*): en vez de una regla fija, calcula la probabilidad de que dos registros sean el mismo con base en cuánto pesa cada campo. La teoría clásica es el modelo de Fellegi y Sunter (1969): una coincidencia de un dato raro (un número fiscal) aporta mucha evidencia; la de un dato común (la ciudad) aporta poca. Es la base de Splink y de varios productos comerciales.

Cualquiera de ellas necesita un umbral, y **todo umbral es una apuesta con dos errores posibles**. Si es bajo, se fusionan clientes distintos (un **falso positivo**, *false positive*: «Tienda San Martín» del Norte con «Tienda San Martín» del Sur, que son dos tiendas diferentes con el mismo nombre). Si es alto, se pierden duplicados verdaderos (un **falso negativo**, *false negative*: un par que sí es el mismo cliente y el sistema no lo une, como «Tienda «Don José»» con «Don José SA», solo 0,746). Para medir el costo se usan dos indicadores:

- La **precisión** (*precision*): de los pares que el sistema fusionaría, qué porcentaje son realmente duplicados.
- La **exhaustividad** (*recall*): de todos los duplicados reales, qué porcentaje encuentra.

En los 200 clientes del ejemplo hay 55 pares que son el mismo cliente (160 clientes distintos para 200 registros). Con distintos umbrales ocurre esto:

| Umbral | Encontrados | Fusiones por error | Perdidos |
|---|---|---|---|
| 0,70 | 54 | 181 | 1 |
| 0,80 | 53 | 34 | 2 |
| 0,85 | 52 | 5 | 3 |
| 0,90 | 48 | 0 | 7 |

Con 0,70 casi no se pierde un duplicado, pero hay 181 pares que un *steward* tendría que revisar o que se fusionarían mal. Con 0,90 no hay un solo error de fusión, pero quedan 7 duplicados sin unir, y el cliente sigue partido. La elección es de negocio: fusionar dos clientes distintos suele costar más (mezcla historiales, créditos y facturas) que dejar un duplicado, y por eso muchas empresas prefieren pecar de prudentes y mandar a revisión la franja del medio.

> **Laboratorio interactivo: Detector de duplicados**
>
> Mueve el umbral de similitud, o usa los cuatro botones, y mira cuántos duplicados reales se encuentran, cuántos se fusionarían por error y cuántos se pierden. Debajo, siete pares para mirar de cerca (tres de «Don José», el de las dos «San Martín», «Los Alpes» contra «Los Andes», «La Despensa» contra «La Esquina» y «Briss» contra «Brisas») muestran qué decide cada umbral. Prueba 0,70: casi nada se pierde, pero la lista de errores es enorme. Prueba 0,90: «Tienda Don José» y «Don José SA» (0,898) ya no se unen.
>
> Son los 200 registros de `clientes-ejemplo.csv` (160 clientes distintos, 55 pares que son el mismo cliente). Los puntajes son los de `datos/pares-duplicados.json`: 235 pares con puntaje de 0,70 o más, con la respuesta correcta. Un duplicado «perdido» incluye el par cuyo puntaje es menor que 0,70 y por eso no aparece en la lista. Datos sintéticos.
>
> Se usa en la página: https://aaramirez.github.io/ciclo-de-vida-del-dato/11-datos-maestros.html#11-lab-1

*Diagrama: **El umbral reparte errores.** Cuatro grupos de tres barras, uno por umbral (0,70; 0,80; 0,85 y 0,90): duplicados encontrados (54, 53, 52 y 48), fusiones por error (181, 34, 5 y 0) y duplicados perdidos (1, 2, 3 y 7). Al subir el umbral baja el rojo y sube el azul: no existe un umbral que elimine los dos errores a la vez, y la barra de fusiones por error a 0,70 domina el dibujo.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/11-datos-maestros.html#11-diagrama-4))

### Práctica (en la terminal): Encuentra los clientes duplicados y compara con la respuesta

*Esta sección tiene código; si no programas, lee el primer párrafo de la práctica y salta al laboratorio.* El proyecto `cvd-ejemplo` compara los 200 clientes de dos en dos y lista los pares que parecen el mismo. Desde la carpeta del proyecto, primero solo los pares y después, con `--evaluar`, comparados con la respuesta correcta del archivo `verdad-duplicados.csv`:

```
# Windows (PowerShell)
python -m cvd duplicados clientes-ejemplo.csv --umbral 0.85
python -m cvd duplicados clientes-ejemplo.csv --umbral 0.85 --evaluar --max 60

# macOS y Linux
python3 -m cvd duplicados clientes-ejemplo.csv --umbral 0.85
python3 -m cvd duplicados clientes-ejemplo.csv --umbral 0.85 --evaluar --max 60
```

La primera salida empieza así (la lista sigue con 57 pares; el puntaje lleva punto decimal, como en el código):

```
200 registros, 19900 pares comparados, umbral 0.85
Pares sobre el umbral: 57

puntaje  id    nombre                      id    nombre                      fiscal
-------  ----  --------------------------  ----  --------------------------  ------
1.000    R002  Minimarket La Fuente        R191  Minimarket La Fuente S.A.   =
1.000    R008  Supermercado Santa Rosa S.  R066  Supermercado Santa Rosa     =
1.000    R009  Minimarket El Ahorro        R014  Minimarket El Ahorro        ?
```

La columna «fiscal» dice si el número fiscal es igual (`=`), distinto (`≠`) o no se puede comparar porque falta en alguno (`?`). Con `--evaluar` aparece una columna más, «¿mismo cliente?», con `sí` o `NO`, y al final el resumen:

```
Comparado con la respuesta (verdad-duplicados.csv): 55 pares duplicados reales.
Encontrados: 52   Falsos positivos (fusión por error): 5   Perdidos: 3
Precisión: 91,2 %   Exhaustividad: 94,5 %
```

1. En la lista completa busca las cinco filas con `NO` (están hacia el final, con puntajes entre 0.882 y 0.851). Anota los nombres.
2. Cambia el umbral a `0.70`, a `0.80` y a `0.90`, y anota los tres números del resumen en cada caso.
3. Busca los pares de «Don José» (R154, R163, R189 y R198) con `--umbral 0.70`. ¿Cuántos aparecen con 0.85 y cuántos con 0.70?

**Qué observar:** a 0,85, de los 57 pares sobre el umbral, 52 son duplicados verdaderos y 5 son falsos positivos: «Comercial El Sol» con «Comercial El Roble» (0.882) y cuatro pares de distribuidoras («La Despensa» con «La Esquina», «La Colina» con «La Económica» y «El Roble» con «El Progreso», este último dos veces), todos con nombres casi iguales y números fiscales que no se pueden comparar. Los 3 perdidos incluyen «Tienda «Don José»» con «Don José SA» (0.746) y «Abarrotes Las Briss» con «Abarrotes Las Brisas» (0.829). Con 0,70 los resultados son 54, 181 y 1; con 0,80, 53, 34 y 2; con 0,90, 48, 0 y 7: igual que en el laboratorio. Observa también lo que el programa **no** hace: no fusiona nada. Solo propone pares, y quien decide es una persona, el *steward*. Son los 200 registros de la muestra sintética, no los 231.500 del CRM.

## El registro de oro (*golden record*) y la supervivencia: qué valor gana cuando dos sistemas discrepan

Cuando se decide que cuatro registros son el mismo cliente, hay que armar **uno**: el **registro de oro** (*golden record*), la mejor versión conocida de ese cliente. Cada campo tiene que ser elegido entre los valores de los registros originales, y para eso se escriben **reglas de supervivencia** (*survivorship rules*): qué valor «sobrevive» cuando hay discrepancia. Las tres más comunes:

- **El más reciente** (*most recent*): gana el valor que se actualizó último. Funciona con datos que envejecen, como una dirección o un teléfono. Falla con empates: en el caso de Don José, los cuatro se actualizaron el mismo día (20-07-2026) y la regla elige el primero de la lista, que resulta ser el peor.
- **El más confiable** (*most trusted source*): gana el sistema al que se le da más crédito. El ERP, que factura, suele ganar en nombre legal y número fiscal. El orden de confianza lo decide el comité, y puede cambiar por campo: el CRM puede ganar en el contacto comercial.
- **El más completo** (*most complete*): gana el valor que no está vacío y pasa la validación; si varios sirven, gana el más repetido entre los registros y, si empatan, el del sistema de más confianza. Es la regla campo por campo, y suele dar mejores resultados que elegir un registro entero.

Dos prácticas sanas para cualquier regla de supervivencia. La primera es **conservar el origen**: el registro de oro debe poder decir de qué registros salió cada dato, para poder explicar una decisión y deshacer una fusión equivocada (en la jerga, *unmerge*). La segunda es **no destruir los registros originales**: se enlazan al maestro, y siguen existiendo en su sistema con su código; así, el ERP puede seguir facturando a «Tienda Don José» (R189) mientras el CRM la ve como el cliente maestro.

> **Laboratorio interactivo: Registro de oro**
>
> Los cuatro registros de «Don José» se muestran lado a lado. Elige una regla de supervivencia (el más reciente, el más confiable o el más completo) y, para la segunda y la tercera, el sistema en que más confías. Mira qué registro queda, de dónde viene cada campo y cuántos de los cuatro controles de calidad supera. Prueba «el más confiable» con el CRM, y después «el más completo» con cualquier sistema.
>
> Los cuatro registros son los de «Tienda Don José» en `clientes-ejemplo.csv` (R154 en el CRM, R163 en la tienda en línea, R189 en el ERP y R198 en el punto de venta); los cuatro tienen teléfono 555-050-9938, región Centro y la misma fecha de actualización (20-07-2026). Celdas en rojo: valores con un problema. Celda azul: el valor que gana. El orden de confianza entre sistemas es un ejemplo: lo fija el comité.
>
> Se usa en la página: https://aaramirez.github.io/ciclo-de-vida-del-dato/11-datos-maestros.html#11-lab-2

## Estilos de MDM: de registro, consolidado, coexistencia y centralizado; y datos de referencia como países, monedas y unidades

Una empresa no tiene que mover todos sus datos a un sistema nuevo para tener datos maestros confiables. Hay cuatro **estilos de arquitectura** de MDM (*MDM implementation styles*), de menos a más intrusivo:

1. **De registro** (*registry*): los sistemas no cambian y el centro solo guarda un **índice** que dice «estos cuatro registros son el mismo cliente» y los enlaza. Es el más rápido de montar; el dato maestro se arma al consultar. Cuando se pregunta por un cliente, el sistema busca en los cuatro lados y reúne la respuesta.
2. **Consolidado** (*consolidation*): el centro recibe copias de los sistemas, las unifica y guarda el registro de oro, pero **no lo devuelve**. Sirve sobre todo para análisis e informes: el cliente único vive en el almacén de datos (*data warehouse*) y los sistemas operativos siguen sucios.
3. **Coexistencia** (*coexistence*): el registro de oro vive en el centro y **se sincroniza en ambos sentidos** con los sistemas, que siguen creando y modificando clientes. Es el término medio más común, y exige resolver los conflictos de sincronización.
4. **Centralizado** (*centralized* o *transaction hub*): los clientes se **crean y se editan solo en el centro**, y los sistemas consumen el dato. Es el más limpio y el más difícil: obliga a cambiar los procesos y las aplicaciones de todas las áreas.

No es una escala de calidad sino de **ambición**: se empieza por uno y se sube. Alimentos Ejemplo bien podría arrancar con el de registro o el consolidado para medir cuánto se repite, y avanzar hacia coexistencia a medida que **Ricardo Sandoval**, el custodio de los sistemas, pueda sincronizar el ERP y el CRM.

*Diagrama: **Cuatro estilos de MDM.** Cuatro recuadros, cada uno con el centro de datos maestros y tres sistemas (ERP, CRM y tienda en línea). En el estilo de registro, líneas punteadas sin flecha: el centro solo enlaza. En el consolidado, flechas desde los sistemas al centro: solo ida, para análisis. En la coexistencia, flechas de doble punta: el registro de oro se sincroniza en los dos sentidos. En el centralizado, flechas del centro hacia los sistemas: el dato se crea en el centro y los sistemas lo consumen.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/11-datos-maestros.html#11-diagrama-5))

**Datos de referencia.** Estos se gestionan con la misma lógica, pero son más sencillos: una lista única y estable, con un dueño, que todos los sistemas usan en vez de inventar la suya. Muchas listas ya tienen un estándar internacional que conviene adoptar en lugar de crear uno propio: los códigos de país (ISO 3166, de la *International Organization for Standardization*, Organización Internacional de Normalización), los de moneda (ISO 4217) y las unidades del Sistema Internacional. La región de Alimentos Ejemplo («Norte», «Centro», «Sur») es una lista propia; que existan «norte», «Nrte» y «sur» en `clientes-ejemplo.csv` es lo que pasa cuando esa lista no se impone en el origen: siete valores para tres regiones.

## Producto único: jerarquías, atributos y códigos de barras como el estándar GS1

El otro maestro grande de Alimentos Ejemplo es el **producto**, cuyo dueño es **Federico Lagos**. El problema no es tanto el duplicado como la **estructura**: el mismo producto se mira de varias maneras. El cliente compra «galletas de avena, caja de 24 paquetes»; Finanzas reporta por **familia** («galletas»); Operaciones planea por **presentación** (el paquete de 200 g, la caja, el pallet); el supermercado necesita un **código de barras** para el escáner. Un maestro de producto bien hecho distingue esos niveles y los enlaza:

| Nivel | Qué es | Ejemplo |
|---|---|---|
| Familia | Agrupación comercial | Galletas |
| Producto | Lo que se vende como idea | Galletas de avena |
| Presentación (SKU, *Stock Keeping Unit*, unidad de mantenimiento de inventario) | Cada variante que se puede almacenar | Caja de 24 paquetes de 200 g |
| Código de barras | Identificador que lee la máquina | el GTIN de la caja (se explica abajo) |

Cada nivel tiene **atributos** (peso, unidad de medida, vida útil, alérgenos, país de origen). Uno de los 150 casos de la cola del Pareto es «unidad de medida del producto mal elegida»: un producto vendido por caja que se guarda por unidad, y el inventario sale multiplicado. Las unidades de medida, claro, son datos de referencia.

**GS1** es la organización internacional que mantiene los estándares de identificación de productos del comercio. Su identificador, el **GTIN** (*Global Trade Item Number*, número global de artículo comercial), es lo que codifican los códigos de barras de los supermercados: el **GTIN-13** (conocido como EAN-13, *European Article Number*, el de los productos de consumo) tiene 13 dígitos. Sus doce primeros dígitos identifican a la empresa y al artículo, y el último es un **dígito de control** (*check digit*) calculado con los anteriores: sirve para detectar un número mal tecleado. El cálculo es sencillo: los doce primeros se multiplican, de izquierda a derecha, por 1 y por 3 alternadamente; se suman; y el dígito de control es lo que falta para llegar a la siguiente decena.

Un ejemplo **ficticio**: tomo los doce dígitos `200123456789`. Los multiplico por 1, 3, 1, 3 y así hasta el final: 2, 0, 0, 3, 2, 9, 4, 15, 6, 21, 8 y 27. Suman 97. Para llegar a 100 faltan 3, y el GTIN-13 completo es **2001234567893**. Es un número **inventado para practicar, con dígito de control válido**, no pertenece a ningún producto real; los verdaderos los asigna GS1 a cada empresa. Si alguien teclea 200123456799**3** (cambia un 8 por un 9), la suma da 98, el control esperado sería 2 y la validación lo rechaza. Esa es una regla de **validez** que casi nunca falta en un buen maestro de productos, y la verificación se puede hacer en el momento de la captura.

*Diagrama: **Anatomía de un GTIN-13 ficticio.** El número 2001234567893 dibujado en trece casillas, con los doce primeros en azul y el último, el dígito de control, en verde. Debajo de cada uno de los doce primeros, el peso (alternando × 1 y × 3) y el producto: 2, 0, 0, 3, 2, 9, 4, 15, 6, 21, 8 y 27. La suma es 97 y el dígito de control es 100 − 97 = 3. Dos recuadros explican qué identifica el número (empresa y artículo, asignados por GS1) y qué detecta el dígito de control (un dígito mal tecleado y casi siempre dos dígitos seguidos intercambiados).* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/11-datos-maestros.html#11-diagrama-6))

La especificación completa está en las [GS1 General Specifications](https://ref.gs1.org/standards/genspecs/) (documento en inglés). Los productos, sus jerarquías y sus códigos se consideran datos maestros **y** de referencia a la vez: un producto es maestro, la lista de unidades de medida es de referencia.

## Para cerrar: cuánto vale unificar

Con el MDM, la diferencia entre 231.500 y 200.000 clientes activos empieza a tener nombre. Los 18.900 registros duplicados del CRM son la parte que este capítulo ataca: se detectan con un umbral, se revisan por franjas, se fusionan con una regla de supervivencia y quedan enlazados al registro de oro. Los otros 12.600 son clientes que no compran hace más de un año y siguen marcados como activos: no son un problema de unicidad sino de oportunidad y de **definición**, y esa se resuelve con el glosario de negocio del [capítulo 12](https://aaramirez.github.io/ciclo-de-vida-del-dato/12-metadatos-catalogo-linaje.html). Con la definición aprobada por el comité, 231.500 se vuelven 200.000 y las dos áreas dicen la misma cifra.

La idea clave: **Un cliente es uno solo aunque lo guarden diez sistemas: el dato maestro se define, se unifica y se comparte desde un solo lugar.**

### Pruébate

- **¿Por qué el error en un dato maestro es más grave que el mismo error en un dato transaccional?**
  Respuesta: Porque el maestro se usa en todas las transacciones que lo mencionan: un cliente duplicado parte su historial en dos y afecta a todos sus pedidos, mientras que un error en un pedido afecta solo a ese pedido.
- **«Tienda Don José» y «Don José SA» dan un puntaje de 0,898. ¿Se fusionan con un umbral de 0,85? ¿Y con uno de 0,90?**
  Respuesta: Con 0,85 sí, porque 0,898 es mayor; con 0,90 no, porque es menor. Por eso un umbral de 0,90 deja sin unir un duplicado verdadero.
- **«Tienda San Martín» del Norte y «Tienda San Martín» del Sur tienen puntaje 0,800. Con un umbral de 0,80, ¿qué pasa y por qué es un error?**
  Respuesta: Se fusionan, pero son dos tiendas distintas (otro número fiscal, otra ciudad, otro contacto): es una fusión por error o falso positivo. Mezclaría sus historiales y sus créditos.
- **¿Qué diferencia hay entre precisión y exhaustividad?**
  Respuesta: La precisión mide cuántos de los pares que el sistema fusiona son realmente duplicados; la exhaustividad mide cuántos de los duplicados reales encuentra.
- **En la regla «el más reciente», los cuatro registros de Don José se actualizaron el mismo día. ¿Qué problema aparece?**
  Respuesta: Hay un empate, y la regla elige por una razón arbitraria (el primero de la lista), que aquí es el registro más pobre. Una regla de supervivencia necesita un criterio de desempate.
- **Un GTIN-13 termina en un dígito de control. ¿Para qué sirve?**
  Respuesta: Para detectar números mal tecleados: se calcula con los otros doce dígitos y, si uno cambia, el control deja de cuadrar y la validación lo rechaza.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo calcula **Jaro-Winkler** el parecido entre dos textos (coincidencias y transposiciones) y por qué da más peso al comienzo de la palabra?
   Pista: busca «Jaro-Winkler similarity example».
2. ¿Qué pasa con un **GTIN** cuando un producto se retira del mercado: puede reasignarse su número a otro producto y después de cuánto tiempo?
   Pista: busca «GTIN allocation rules reuse discontinued».
3. ¿Cómo se calcula el dígito de control de un **ISBN-10** y en qué se diferencia del GTIN-13?
   Pista: busca «ISBN-10 check digit modulo 11».
4. ¿Qué es la **normalización Unicode** (formas NFC, de composición, y NFD, de descomposición) y por qué «José» escrito de dos maneras puede ser dos textos distintos para un sistema?
   Pista: busca «Unicode normalization NFC NFD accents».

### Para saber más

- [GS1: especificaciones generales (inglés)](https://ref.gs1.org/standards/genspecs/) · referencia
- [Distancia de Levenshtein (Wikipedia)](https://en.wikipedia.org/wiki/Levenshtein_distance) · lectura
- [Similitud de Jaro-Winkler (Wikipedia)](https://en.wikipedia.org/wiki/Jaro%E2%80%93Winkler_distance) · lectura
- [GTIN (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Global_Trade_Item_Number) · lectura
