---
titulo: "Medir la calidad: tableros, causa raíz y mejora continua"
curso: "Ciclo de vida y gobierno del dato: de la captura a la eliminación"
posicion: "Capítulo 10 de 16"
url: https://aaramirez.github.io/ciclo-de-vida-del-dato/10-medir-la-calidad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Medir la calidad: tableros, causa raíz y mejora continua

*Gabriela Ferreyra ya tiene las reglas de calidad escritas, pero a fin de mes el comité le pregunta lo mismo de siempre: «¿estamos mejor o peor?». Este capítulo convierte las reglas en indicadores y en un tablero con semáforo, enseña a buscar la causa raíz con el Pareto y los cinco porqués, compara dónde conviene corregir un error y presenta la observabilidad de datos, que vigila la calidad todos los días.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ciclo-de-vida-del-dato/10-medir-la-calidad.html.

**Gabriela Ferreyra**, jefa de datos y gobierno del dato de **Alimentos Ejemplo**, tiene en la mano las doce reglas de calidad que armó con el ejercicio del [capítulo 9](https://aaramirez.github.io/ciclo-de-vida-del-dato/09-calidad-del-dato.html). El jueves, en el comité de gobierno del dato, **Valeria Saavedra** la interrumpe: «Las reglas están muy bien, pero dime en una frase si el dato de clientes está mejor o peor que el mes pasado, y qué hacemos». Gabriela se da cuenta de que le falta la segunda mitad del trabajo: medir de forma que la respuesta salga sola y entender de dónde vienen las fallas para que no vuelvan. Eso es este capítulo. Todos los datos son sintéticos y los usas en tu computadora con el proyecto `cvd-ejemplo` (cómo descargarlo está en el [capítulo 1](https://aaramirez.github.io/ciclo-de-vida-del-dato/01-el-dato-como-activo.html)).

## El termómetro y la fiebre: medir no cura, pero sin medir no se sabe

Un niño amanece caliente. El termómetro no le baja la fiebre, pero sin él los padres solo saben que «está mal»: no saben si son 37,5 o 40, ni si después de la medicina bajó. Medir tampoco dice **por qué** hay fiebre: para eso está el médico, que busca la causa. Con los datos pasa lo mismo, y el trabajo tiene tres movimientos distintos que conviene no mezclar:

- **Medir** dice cuánto falla y si empeora.
- **Encontrar la causa raíz** (*root cause analysis*, el análisis que lleva del síntoma a la causa que lo origina) dice por qué falla.
- **Corregir** quita la causa para que el error no vuelva.

Muchas empresas se quedan en el primer movimiento: hacen un tablero muy bonito de lo que está mal y nadie lo usa para decidir nada. Otras se saltan al tercero: limpian datos cada mes sin saber qué los ensucia, y la fiebre vuelve. El ciclo completo tiene cinco pasos: medir, priorizar, buscar la causa, corregir y verificar. Lo recorres entero en este capítulo.

> **Imagínalo así.** El termómetro y el médico. El termómetro (el tablero de calidad) te dice que hay fiebre y si la medicina funciona. El médico (el análisis de causa raíz) busca por qué hay fiebre. Un termómetro sin médico produce preocupación; un médico sin termómetro, intuición. Gobernar la calidad del dato necesita los dos, y que alguien tome la decisión de tratar.

*Diagrama: **El ciclo de mejora de la calidad.** Cinco cajas: medir, priorizar, causa raíz, corregir y verificar, con una flecha que vuelve de verificar a medir. Debajo de cada paso va la herramienta que se usa (tablero con semáforo, Pareto, cinco porqués e Ishikawa, corrección en el origen, comparación con el mes anterior). Una línea punteada indica el atajo que más se olvida: si el indicador no bajó, no se da por buena la corrección y se busca otra causa. El ejemplo de la esquina es la unicidad del dominio proveedor, que cae de 90,5 % a 89,0 % entre octubre y noviembre.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/10-medir-la-calidad.html#10-diagrama-1))

## Indicadores de calidad: porcentaje de cumplimiento por regla, por dimensión y por dominio

Una **regla de calidad** (*data quality rule*) es una condición que un dato debe cumplir, por ejemplo «el teléfono tiene el formato 555-123-4567». Cada regla produce un número muy simple: de los registros evaluados, cuántos la cumplen. Ese es el **porcentaje de cumplimiento** (*conformance rate*): si de 200 clientes 192 tienen teléfono con formato válido, el cumplimiento de la regla es 96,0 %.

Un indicador por regla sirve a quien corrige, pero abruma a quien decide. Por eso los cumplimientos se **agregan** en tres niveles, de lo más fino a lo más resumido:

1. **Por regla**: «el teléfono tiene formato válido», 96,0 %.
2. **Por dimensión**: las reglas de un mismo tipo se juntan en una de las seis dimensiones del [capítulo 9](https://aaramirez.github.io/ciclo-de-vida-del-dato/09-calidad-del-dato.html), que siempre van en este orden: exactitud, completitud, oportunidad, consistencia, unicidad y validez. «La validez del dominio cliente es 94,1 %.»
3. **Por dominio de datos** (*data domain*, el conjunto de datos de un tema de la empresa, como cliente o proveedor): el promedio de sus seis dimensiones. «El dominio cliente está en 92,3 %.»

Agregar hace perder detalle, y por eso el promedio nunca debe ser lo único que se muestre. Un dominio puede tener un promedio aceptable y una dimensión en el piso. En el tablero de noviembre de 2026 de Alimentos Ejemplo, el dominio **empleado** promedia 98,1 % y la oportunidad de sus datos está en 95,4 %: el promedio esconde que los datos de personal se actualizan tarde.

También importa **sobre cuántos registros** se mide. El cumplimiento de 231.500 clientes es otra cosa que el de 200 clientes de la muestra con la que practicas: un 91,5 % de completitud sobre 231.500 registros son más de 19.000 registros incompletos. Un buen tablero muestra el porcentaje y el número de registros evaluados. En el proyecto de ejemplo, el tablero de noviembre evalúa 231.500 registros de cliente, 1.240 de proveedor, 4.200 de producto, 98.000 de finanzas y 1.000 de empleado. Esas cifras son del tablero sintético: **no son extrapolables** a los porcentajes del archivo `clientes-ejemplo.csv`, que es una muestra de 200 registros con más problemas a propósito.

> **En la práctica.** Las reglas de calidad se escriben y se miden con herramientas de calidad y pruebas de datos. **Great Expectations** (biblioteca de código abierto en Python) las llama «expectativas»; **Soda** las llama «chequeos»; **dbt** (una herramienta de transformación de datos) las llama «pruebas»; y los catálogos como **OpenMetadata** o **DataHub** guardan el resultado junto a la tabla. Cambia el nombre, no la idea: una condición, un conteo de lo que cumple y un porcentaje. El capítulo [16](https://aaramirez.github.io/ciclo-de-vida-del-dato/16-tecnologia-del-gobierno.html) compara las familias de herramientas.

## Umbrales y semáforos: cuándo un dato es suficientemente bueno

Un porcentaje solo no dice nada si no se sabe cuánto es «suficiente». Para eso se fija un **umbral** (*threshold*), el valor a partir del cual el indicador se considera aceptable, y se dibuja con un **semáforo** (*traffic light*, la escala de tres colores). Alimentos Ejemplo usa en este curso el que aprobó el comité:

| Color | Regla | Qué significa | Qué se hace |
|---|---|---|---|
| Verde | 98 % o más | El dato sirve para su uso | Se vigila |
| Ámbar | de 95 % a menos de 98 % | Sirve, pero se degrada | Se corrige en el trimestre |
| Rojo | menos de 95 % | No sirve para decidir con confianza | Se corrige ya y se informa al comité |

Tres advertencias sobre los umbrales, que son donde más se equivocan los tableros:

**El umbral lo fija el uso, no la comodidad.** El mismo 96 % puede ser excelente para el correo de una campaña de mercadeo y peligroso para el número fiscal de una factura. Es la idea de «apto para el uso» (*fit for purpose*) del capítulo anterior. Por eso cada regla puede tener su propio umbral, y el semáforo del ejemplo (el mismo para todos) es una simplificación para que el comité pueda leerlo.

**Mover el umbral cambia el color, no el dato.** Si bajas el verde de 98 % a 90 %, el tablero se pone verde y el dato sigue igual. Es la tentación de todo comité con un dominio en rojo. El primer laboratorio te deja comprobarlo: en noviembre, el dominio proveedor cae a rojo con 94,8 %, y basta mover un deslizador para «arreglarlo» sin tocar un solo registro.

**El semáforo necesita una segunda señal: la tendencia.** Un dominio en 95,1 % (ámbar) que viene de 97 % es una alarma; uno en 95,1 % que viene de 93 % es una mejora. Por eso el tablero muestra el cambio frente al mes anterior. Los indicadores se estudian a fondo, con su ficha, meta y dueño, en el curso [«Definir indicadores»](https://aaramirez.github.io/definicion-de-indicadores/temario.html) (en preparación): aquí basta con saber leer el semáforo.

> **Laboratorio interactivo: Tablero de calidad**
>
> Elige el mes y mueve los dos deslizadores de umbral. Mira cómo cambian los colores de las 30 casillas (cinco dominios por seis dimensiones) y de los promedios. Pasa de octubre a noviembre con los umbrales del comité (98 % y 95 %): el dominio proveedor cae de ámbar a rojo. Después baja el verde a 90 % y mira que el tablero se pone verde sin que cambie ningún dato.
>
> Datos sintéticos de Alimentos Ejemplo, corte 30-11-2026 (los de `calidad-mensual.csv`). El ámbar no puede quedar por encima del verde: si subes uno, el otro lo sigue.
>
> Se usa en la página: https://aaramirez.github.io/ciclo-de-vida-del-dato/10-medir-la-calidad.html#10-lab-1

*Diagrama: **Tres vistas del mismo tablero.** Arriba, lo que ve el comité de gobierno cada mes: un semáforo por dominio (cliente 92,3 % rojo, producto 98,8 % verde, proveedor 94,8 % rojo, finanzas 99,5 % verde, empleado 98,1 % verde). En medio, lo que ve el dueño del dominio cliente cada semana: las seis dimensiones, con la exactitud en ámbar y las otras cinco en rojo. Abajo, lo que ve el *data steward* cada día: cada regla y cuántos registros la incumplen; ese nivel se ilustra con las reglas de la muestra de 200 clientes del capítulo 9, no con el tablero de 231.500 registros. Las flechas indican que el comité «se acerca» al dominio en rojo, y el dueño, a la regla que falla.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/10-medir-la-calidad.html#10-diagrama-2))

## El tablero de calidad: qué ve el steward, qué ve el dueño y qué ve el comité

Un solo tablero para todos no funciona, porque cada rol decide algo distinto. Se diseña por **niveles de detalle**, y cada uno responde a una pregunta:

- **El comité de gobierno del dato** (Valeria preside; participan los cinco dueños de dominio, Ricardo Sandoval y Gabriela) se reúne una vez al mes. Pregunta: «¿qué dominio necesita una decisión mía?». Ve un semáforo por dominio, la tendencia de seis meses y las tres decisiones pendientes. Si ve más que eso, se pierde en el detalle.
- **El dueño del dominio** (*data owner*, quien responde por el dato; **Marcela Bustos** en el dominio cliente) mira cada semana. Pregunta: «¿qué dimensión se está cayendo y qué área lo causa?». Ve las seis dimensiones, el cambio frente al mes anterior y el Pareto de causas.
- **El *data steward*** (responsable del significado y la calidad del dato; **Diana Cuevas** en cliente y proveedor) trabaja cada día. Pregunta: «¿qué registros tengo que arreglar o a quién se los devuelvo?». Ve regla por regla y la lista de registros que fallan.

El tablero de ejemplo del proyecto trae el nivel de dominio y de dimensión, los cambios frente al mes anterior y el Pareto, en una salida de terminal; el detalle regla por regla, que es el nivel del *steward*, se ve con la práctica del capítulo 9 (`python -m cvd perfil`) y en la figura con las cifras de esa muestra de 200 clientes. Un tablero real vive en una herramienta de inteligencia de negocios o en el mismo catálogo, y cumple unas pocas reglas de diseño que valen para cualquiera:

1. **Menos de diez números por pantalla** para quien decide, y cada número con un color y una palabra, nunca solo color: uno de cada doce hombres tiene alguna forma de daltonismo y puede no distinguir el verde del rojo.
2. **Siempre el cambio frente al periodo anterior**, para que el semáforo no engañe.
3. **Cada indicador con un nombre y un responsable.** Un indicador de calidad sin dueño es adorno.
4. **Un enlace al detalle**: del dominio a la dimensión, de la dimensión a la regla y de la regla a los registros.
5. **Fecha de corte visible.** El tablero de ejemplo es «Tablero de calidad · 2026-11», con datos al 30-11-2026.

Una trampa de diseño: un tablero que cambia los umbrales sin avisar. Cada cambio de umbral queda anotado con su fecha y quién lo aprobó, porque cambia el significado de toda la serie histórica.

### Práctica (en la terminal): Lee el tablero de calidad de noviembre y compáralo con octubre

*Esta sección tiene código; si no programas, lee el primer párrafo de la práctica y salta al laboratorio.* El proyecto `cvd-ejemplo` trae un tablero de calidad de dos meses. Desde la carpeta del proyecto (cómo descargarlo está en el [capítulo 1](https://aaramirez.github.io/ciclo-de-vida-del-dato/01-el-dato-como-activo.html)), corre el de noviembre y después el de octubre:

```
# Windows (PowerShell)
python -m cvd calidad --tablero
python -m cvd calidad --tablero --mes anterior

# macOS y Linux
python3 -m cvd calidad --tablero
python3 -m cvd calidad --tablero --mes anterior
```

El primer comando muestra una tabla como esta (se recorta la parte de abajo):

```
Tablero de calidad · 2026-11 (semáforo: verde ≥ 98,0 %, ámbar ≥ 95,0 %, rojo debajo)

dominio    exactitud  completitud  oportunidad  consistencia  unicidad  validez  promedio
---------  ---------  -----------  -----------  ------------  --------  -------  ----------
cliente    96,2 Á     91,5 R       88,0 R       93,4 R        90,6 R    94,1 R   92,3 rojo
producto   99,1 V     98,7 V       97,5 Á       98,9 V        99,6 V    99,2 V   98,8 verde
proveedor  97,8 Á     95,2 Á       93,1 R       96,0 Á        89,0 R    97,4 Á   94,8 rojo
finanzas   99,7 V     99,5 V       98,8 V       99,3 V        99,9 V    99,6 V   99,5 verde
empleado   98,5 V     97,9 Á       95,4 Á       98,1 V        99,8 V    98,7 V   98,1 verde
```

Debajo trae «Cambios frente a 2026-10» (la caída mayor: completitud de cliente, de 93,3 a 91,5, y unicidad de proveedor, de 90,5 a 89,0) y el Pareto de las fallas por causa. Con `--mes anterior`, el tablero de octubre no trae esa parte, porque no hay un mes anterior a octubre en los datos. Los umbrales se pueden cambiar con `--verde` y `--ambar`, por ejemplo `python -m cvd calidad --tablero --verde 90`.

1. Anota en una tabla el promedio de cada dominio en octubre y noviembre.
2. Busca el dominio que cambió de color. Después busca, en «Cambios», qué dimensión explica el cambio.
3. Repite con `--verde 90 --ambar 80` y mira cuántos dominios cambian de color.

**Qué observar:** el dominio **proveedor** pasó de ámbar (95,1 %) en octubre a rojo (94,8 %) en noviembre, y la dimensión que lo explica es la **unicidad** (de 90,5 % a 89,0 %): el mismo proveedor creado por cada sede de compras, como «Envases del Litoral» y sus cuatro códigos. El dominio **cliente** sigue en rojo (de 93,0 % a 92,3 %) y su peor caída es la completitud. Producto, finanzas y empleado no cambian. Con los umbrales relajados, los dos dominios en rojo se ponen verdes sin que cambie ningún registro. Estas cifras son de un tablero sintético, no de la muestra de 200 clientes.

## Causa raíz: los cinco porqués, el diagrama de Ishikawa y el Pareto aplicados a datos

El tablero dice que la completitud del dominio cliente cayó. ¿Y ahora qué? Hay tres herramientas clásicas de calidad, nacidas en la industria, que sirven igual para datos.

**El Pareto: primero, dónde.** El **diagrama de Pareto** (*Pareto chart*) ordena las causas de un problema de la mayor a la menor y suma el porcentaje acumulado. Está inspirada en la observación del economista Vilfredo Pareto, del siglo XIX, de que unos pocos concentran la mayor parte; aplicada a las causas de los problemas de calidad (un uso que popularizó Joseph Juran), dice que unas pocas causas explican la mayoría de los efectos. La «regla 80/20» es su resumen popular; en la práctica el reparto exacto cambia caso a caso. En el tablero de noviembre de Alimentos Ejemplo hay **5.000 fallas** repartidas en ocho causas. Las dos primeras (teléfono o correo mal escrito en el alta del vendedor, 1.850; y cliente dado de alta otra vez en vez de buscarlo, 1.200) suman **3.050, el 61,0 %**. Si se corrigen esas dos, quedan 1.950. Corregir las seis últimas juntas, con muchísimo más trabajo, quitaría 1.950 también, pero repartido entre cuatro áreas. La primera conversación del comité es, por tanto, a quién le toca cada causa grande.

> **Laboratorio interactivo: Pareto de errores**
>
> Mira las ocho causas de las 5.000 fallas de noviembre, ordenadas de la mayor a la menor. Toca una causa para marcarla como corregida y mira cuánto baja el total. Usa el botón «Quitar las dos principales» y compara con corregir las seis de la cola: verás por qué se empieza por lo que más pesa.
>
> Toca una causa para marcarla como corregida en el origen (o quita las dos principales con el botón). Son las 5.000 fallas de noviembre de 2026 de `fallas-noviembre.csv`, datos sintéticos. El porcentaje acumulado se calcula sobre el orden original, de la causa mayor a la menor.
>
> Se usa en la página: https://aaramirez.github.io/ciclo-de-vida-del-dato/10-medir-la-calidad.html#10-lab-2

*Diagrama: **Pareto de las 5.000 fallas de noviembre.** Ocho barras de la mayor a la menor: teléfono o correo mal escrito (1.850), cliente dado de alta otra vez (1.200), dirección de entrega sin ciudad o con ciudad de otra región (650), estado «activo» sin actualizar (480), fecha de la lista de precios (300), proveedor por cada sede (220), unidad de medida (150) y otras causas (150). Una línea naranja suma el porcentaje acumulado: 37,0 %, 61,0 %, 74,0 %, 83,6 %, 89,6 %, 94,0 %, 97,0 % y 100 %. Las dos primeras barras, resaltadas, concentran el 61,0 %.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/10-medir-la-calidad.html#10-diagrama-3))

**Los cinco porqués: después, por qué.** El Pareto dice dónde; no dice por qué. La técnica de los **cinco porqués** (*5 Whys*), asociada a Toyota, consiste en preguntar «¿por qué?» una y otra vez, y responder con hechos, hasta llegar a una causa que se pueda corregir. Cinco es una guía, no una ley: a veces bastan tres. Dos reglas la hacen funcionar: cada respuesta se comprueba en los hechos (no se supone), y las respuestas buscan fallas del **proceso**, no culpables. Si la cadena termina en «el vendedor es descuidado», se hizo mal: se quedó en una persona y el error volverá con la siguiente.

**Ishikawa: todas las causas posibles, ordenadas.** El **diagrama de Ishikawa** (*Ishikawa diagram* o *fishbone diagram*, espina de pescado), de Kaoru Ishikawa, pone el problema en la cabeza del pescado y las causas posibles en espinas por categoría. Las categorías clásicas de manufactura (las «6 M») se adaptan a datos: **personas, proceso, sistema, datos de referencia, medición y gobierno**. Sirve al principio, para no olvidar ninguna familia de causas, y la cadena de porqués sigue la más prometedora hasta el fondo.

*Diagrama: **Ishikawa del problema «650 fallas de dirección de entrega».** Un pescado con la cabeza a la derecha («650 fallas: dirección sin ciudad o con ciudad de otra región») y seis espinas: personas (teclean con prisa, sin capacitación), proceso (se copió la hoja de pedido en papel), sistema (la app de preventa tiene un solo campo libre), datos de referencia (no hay lista de ciudades ligada a la región), medición (un promedio de dominio y no una regla por campo) y gobierno (nadie es dueño de la dirección en el alta). La causa más profunda es la de gobierno.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/10-medir-la-calidad.html#10-diagrama-4))

El tercer laboratorio sigue una cadena de cinco porqués completa, con el caso de la dirección de entrega.

> **Laboratorio interactivo: Los cinco porqués**
>
> Parte del síntoma: 650 pedidos de noviembre con la dirección sin ciudad o con una ciudad de otra región. En cada paso elige la respuesta que sigue la causa del proceso (hay otras que culpan a una persona o se quedan en el síntoma). Al final elige dónde pones la corrección y mira qué consecuencia tiene cada opción.
>
> Un caso de Alimentos Ejemplo (datos sintéticos): 650 fallas de noviembre por «dirección de entrega sin ciudad o con ciudad de otra región». En cada paso hay una respuesta que sigue la causa del proceso y otras que se quedan en el síntoma o buscan culpables. Equivocarte no cuesta nada: el laboratorio te dice por qué.
>
> Se usa en la página: https://aaramirez.github.io/ciclo-de-vida-del-dato/10-medir-la-calidad.html#10-lab-3

## Corregir en el origen, en el camino o al consumir: costos de cada opción

Una vez conocida la causa, hay tres lugares donde puede corregirse un error:

1. **En el origen** (*at the source*): donde el dato nace. Es una lista cerrada de ciudades en el formulario, un campo obligatorio, una validación del número fiscal. Cuesta una vez y evita todos los errores futuros de esa clase.
2. **En el camino** (*in transit*): mientras el dato se mueve, por ejemplo en la carga nocturna de las 02:00 hacia el almacén de datos (*data warehouse*). Se unifican las regiones («norte», «Nrte», «Norte» pasan a «Norte»). Es más barato que el consumo, pero se paga en cada carga y el sistema de origen sigue produciendo suciedad.
3. **Al consumir** (*at consumption*): cuando alguien arregla el dato en el informe o en su hoja de cálculo. Cuesta lo menos hoy y lo más mañana: cada persona arregla a su manera y, de paso, nacen cifras distintas, como los 231.500 contra 200.000 clientes activos del caso de Gabriela.

Una regla práctica: **corrige en el origen todo lo que puedas, en el camino lo que no controles y al consumir solo lo urgente**, siempre con un aviso al dueño del dato para que alguien cierre la causa. A veces el origen no es de la empresa (un proveedor que manda un archivo mal formado) y el camino es lo único posible; incluso entonces conviene medir cuánto se corrige para poder reclamar al origen.

*Diagrama: **Cuánto cuesta corregir el mismo error según dónde se corrige.** Tres barras crecientes: en el origen, al teclear (costo relativo 1), en el camino, ya dentro del almacén (alrededor de 10) y al consumir, en el informe o ante el cliente (alrededor de 100). Una nota advierte que son órdenes de magnitud ilustrativos de la regla del 1-10-100, que se cita mucho pero casi nunca se midió.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/10-medir-la-calidad.html#10-diagrama-5))

Las 5.000 fallas de noviembre muestran quién corrige qué. Las dos causas mayores nacen en el alta del vendedor (captura), así que son del área comercial. La tercera, la ciudad de la dirección, también. Las dos de la cola son de otras áreas: la fecha de la lista de precios, de finanzas y de tecnología de la información (TI); y el proveedor creado por cada sede, de compras, con Sebastián Prieto como dueño del dominio. **Ricardo Sandoval**, como custodio de los sistemas, no es dueño de ningún dominio: cambia la aplicación cuando el dueño lo pide. Por eso el tablero no se queda en una cifra: cada causa tiene un área responsable y una persona que decide.

## Observabilidad de datos: frescura, volumen, esquema y distribución, y los incidentes de datos

El tablero mensual detecta los problemas tarde. Si el 14 del mes la carga de las 02:00 deja de correr y el tablero de ventas muestra los datos del día 13, lo descubre quien abre el tablero y lo ve raro, probablemente cuando ya tomó una decisión con él. La **observabilidad de datos** (*data observability*) toma la idea de los sistemas informáticos, que se vigilan todo el día con alertas, y la lleva a los datos: se mide su salud **continuamente** y se avisa al responsable cuando algo se sale de lo normal, antes de que llegue al consumidor.

Se vigilan cuatro señales, que se llaman a veces «pilares», más una quinta que une todo, el linaje del [capítulo 12](https://aaramirez.github.io/ciclo-de-vida-del-dato/12-metadatos-catalogo-linaje.html):

- **Frescura** (*freshness*): ¿los datos llegaron a la hora esperada? La carga de las 02:00 que no corrió.
- **Volumen** (*volume*): ¿llegó la cantidad esperada? Alimentos Ejemplo recibe unos 2.780 pedidos al día; si de pronto entran 120, algo se rompió, aunque cada pedido sea válido.
- **Esquema** (*schema*): ¿la forma es la de siempre? Alguien renombra la columna `estado` de `crm.cuentas` (la tabla de cuentas del CRM, *Customer Relationship Management*, el sistema de clientes de Comercial) y todos los consumidores que la usan se rompen en silencio.
- **Distribución** (*distribution*): ¿los valores se parecen a lo habitual? Si de pronto el 40 % de las regiones dice «Nrte», un cambio en la captura introdujo un error.

Un **incidente de datos** (*data incident*) es una alerta confirmada: sigue un flujo parecido al de un incidente de sistemas. Salta la alerta, el dueño del dominio o su *steward* confirma si es real, el custodio y el *steward* corrigen la causa en la fuente o en la carga, y se avisa a los consumidores afectados. El linaje dice **a quiénes** avisar (en el capítulo 12 verás que «clientes activos» tiene tres consumidores).

*Diagrama: **Cuatro señales y un incidente.** Arriba, cuatro tarjetas con la pregunta de cada señal y un ejemplo de Alimentos Ejemplo: frescura (la carga de las 02:00 no corrió), volumen (120 pedidos en vez de unos 2.780), esquema (la columna estado cambió de nombre) y distribución (40 % de regiones en «Nrte»). Debajo, el flujo de un incidente en cuatro pasos: alerta, el dueño del dominio confirma, el custodio y el *steward* corrigen y se avisa a los consumidores según el linaje.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/10-medir-la-calidad.html#10-diagrama-6))

Las herramientas son las mismas familias del recuadro de arriba más las **plataformas de observabilidad** (por ejemplo, Monte Carlo, entre otras, que son productos comerciales: aparecen aquí solo como ejemplo del mercado). El recorrido técnico de las cargas y los pipelines está en el curso de [«Ingeniería de datos»](https://aaramirez.github.io/ingenieria-de-datos/). Y las reglas de Great Expectations que corres en la segunda práctica pueden ejecutarse justo después de cada carga: esa es la frontera entre una prueba de calidad y la observabilidad.

## El costo de la mala calidad: la regla del 1-10-100 y por qué hay que tomarla con cautela

Para pedir presupuesto, alguien tiene que decir cuánto cuesta no hacer nada. La cifra más repetida es la **regla del 1-10-100**, que se atribuye a George Labovitz y Yu Sang Chang (1992): corregir un error cuando se previene cuesta 1, cuando se detecta después cuesta 10 y cuando ya llegó al cliente cuesta 100. El diagrama de más arriba la muestra con las tres posiciones del apartado anterior.

La regla sirve para entender una **dirección** (más tarde sale más caro), pero hay que tomarla con cautela por tres razones:

- **Los números son un orden de magnitud, no una medida.** No hay una medición pública, por industria, que confirme exactamente 1, 10 y 100. Es una buena metáfora, mal usada como dato.
- **Cada error tiene su propio costo.** Un teléfono mal escrito cuesta una llamada perdida; un número fiscal incorrecto en una factura puede costar una sanción. Para calcular el costo de **tu** empresa, hay que medirlo: cuántas horas gasta el equipo de cierre en conciliar, cuántos pedidos se devuelven por dirección errónea, cuántas facturas se reemiten.
- **Hay costos de oportunidad que no se ven**: la decisión que no se tomó porque nadie confiaba en la cifra.

La forma honesta de presentarlo al comité es con un caso concreto y calculado: «las 650 direcciones erróneas de noviembre generaron tantas entregas reprogramadas, a tanto cada una». Gabriela empieza por ahí y no por una regla citada de un libro.

## Great Expectations: las reglas como código que se ejecuta solo

Las reglas del [capítulo 9](https://aaramirez.github.io/ciclo-de-vida-del-dato/09-calidad-del-dato.html) están escritas en un archivo, `reglas-ejemplo.yml`, que lee el proyecto de ejemplo. Una **expectativa** (*expectation*) de **Great Expectations** es la misma idea con otra forma: una afirmación sobre una columna, escrita en Python, que se puede ejecutar contra cualquier tabla. «Se espera que la región esté en la lista Norte, Centro y Sur.» Lo que obtienes al ejecutarla es un resultado con el número de elementos que fallan, el porcentaje y una muestra de los valores que se salieron.

### Práctica (en la terminal): Escribe y corre expectativas de Great Expectations sobre los clientes

*Esta sección tiene código; si no programas, lee el primer párrafo de la práctica y salta a «Qué observar».* **Great Expectations** es una biblioteca de código abierto, **no** viene con `cvd-ejemplo`: se instala con `pip` (*Pip Installs Packages*, el instalador de paquetes de Python) en un **entorno virtual**, una carpeta aislada con su propia copia de Python, para no tocar el Python del sistema. Desde la carpeta `cvd-ejemplo`:

```
# Windows (PowerShell)
python -m venv .venv
.venv\Scripts\python -m pip install great-expectations
.venv\Scripts\python cap10\expectativas_clientes.py

# macOS y Linux
python3 -m venv .venv
.venv/bin/python -m pip install great-expectations
.venv/bin/python cap10/expectativas_clientes.py
```

La instalación descarga varias bibliotecas (pandas, para trabajar con tablas; numpy, *Numerical Python*, para cálculo con números; scipy, *Scientific Python*, para cálculo científico; y otras), puede tardar uno o dos minutos y necesita internet solo esta vez. Probada con **great-expectations 1.25.0** en diciembre de 2026 y Python 3.12; la interfaz de la biblioteca cambió mucho entre la versión 0.x y la 1.x, así que si la tuya es más nueva y falla, el cambio estará en los nombres de las clases del archivo `cap10/expectativas_clientes.py`. La salida:

```
great-expectations 1.25.0 · clientes-ejemplo.csv

expectativa           dimensión    resultado  fallan    de       %
correo_obligatorio    completitud  FALLA          12   200     6,0
telefono_formato      validez      FALLA           8   200     4,0
region_valida         validez      FALLA           8   200     4,0
limite_credito_rango  validez      FALLA           3   200     1,5
estado_valido         validez      PASA            0   200     0,0
numero_fiscal_unico   unicidad     FALLA          53   200    26,5

Valores de region fuera de la lista (muestra): ['sur', 'norte', 'Nrte', 'norte', 'norte', 'Nrte', 'sur', 'centro']
```

1. Abre `cap10/expectativas_clientes.py` y busca la lista `EXPECTATIVAS`: cada línea es una regla. Cuenta cuántas son de completitud, validez y unicidad.
2. Agrega una más: `("segmento_valido", "validez", gxe.ExpectColumnValuesToBeInSet(column="segmento", value_set=["Tienda de barrio", "Supermercado", "Distribuidor", "Exportador", "En línea"]))`, y vuelve a correr.
3. Cambia el rango de `limite_credito_rango`, de 200000 a 20000, y mira cuántos registros fallan ahora.

**Qué observar:** cada expectativa es una sola línea que se lee casi como una frase. Los 53 de `numero_fiscal_unico` son los mismos 53 registros que la regla del capítulo 9 marcó (los duplicados comparten número fiscal); el 4,0 % de `region_valida` son los valores «sur», «norte», «centro» y «Nrte», y `estado_valido` pasa porque ahí el sistema sí controla los valores. Una expectativa que falla no rompe el programa: devuelve un resultado que el sistema puede guardar, mostrar en un tablero o usar para detener una carga. Esa decisión (parar o avisar) es de gobierno, no de herramienta. Cuando termines, borra la carpeta `.venv`.

## Para cerrar: de la medida a la decisión

Gabriela vuelve al comité con tres hojas. La primera, el tablero con los dos dominios en rojo (cliente 92,3 % y proveedor 94,8 %). La segunda, el Pareto: las dos causas mayores, 61,0 % de las fallas, nacen en el alta del vendedor y tienen dueña, Marcela Bustos. La tercera, la causa raíz de la dirección: nadie era dueño de la dirección en el alta. Valeria aprueba dos acciones: cambiar la app de preventa para validar el teléfono, el correo y la ciudad en el origen, y mostrar los dominios en rojo todos los meses con su tendencia. El siguiente capítulo ataca la segunda causa mayor, el cliente dado de alta otra vez en vez de buscarlo, que cuesta duplicados y los 18.900 registros repetidos del CRM (el sistema de clientes de Comercial): es el tema de los **datos maestros**, en el [capítulo 11](https://aaramirez.github.io/ciclo-de-vida-del-dato/11-datos-maestros.html).

La idea clave: **La calidad se gestiona como un proceso: se mide, se busca la causa raíz y se corrige donde nace el error.**

### Pruébate

- **En noviembre el dominio proveedor tiene 94,8 % y en octubre tenía 95,1 %. Con el semáforo del comité, ¿cambió de color y por qué?**
  Respuesta: Sí: pasó de ámbar (95,1 %, entre 95 % y menos de 98 %) a rojo (94,8 %, menos de 95 %). La dimensión que más empeoró fue la unicidad, de 90,5 % a 89,0 %.
- **Un compañero propone bajar el umbral verde de 98 % a 90 % «para que el tablero se vea mejor». ¿Qué le contestas?**
  Respuesta: Que cambiaría el color pero no el dato: los mismos registros fallarían. El umbral se fija por el uso del dato y con aprobación del comité, y cada cambio se anota porque altera la serie histórica.
- **¿Por qué el Pareto de noviembre dice que se empiece por las dos primeras causas y no por las seis últimas?**
  Respuesta: Porque las dos primeras explican 3.050 de 5.000 fallas (61,0 %) y las seis últimas juntas, 1.950 (39,0 %) repartidas entre varias áreas. Con menos trabajo se quita más.
- **En los cinco porqués, la cadena termina en «el vendedor es descuidado». ¿Qué está mal?**
  Respuesta: Que busca un culpable y no una falla del proceso, y por eso la corrección (regañar o capacitar) no evita que el error vuelva con la siguiente persona. Hay que seguir preguntando por qué el proceso permite el error.
- **¿Qué diferencia hay entre un tablero mensual de calidad y la observabilidad de datos?**
  Respuesta: El tablero mide en un corte, una vez al mes, y se mira a posteriori. La observabilidad vigila frescura, volumen, esquema y distribución todo el tiempo y avisa antes de que el dato dañado llegue al consumidor.
- **¿Por qué hay que tomar con cautela la regla del 1-10-100?**
  Respuesta: Porque es un orden de magnitud sin una medición pública que la respalde, y el costo real de un error depende del caso. Sirve para argumentar la dirección, no para presupuestar.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **gráfico de control** (*control chart*) y cómo distingue un cambio real de la variación normal de un indicador de calidad?
   Pista: busca «control chart statistical process control».
2. ¿Qué es la **curva de Lorenz** y qué tiene en común con el gráfico de Pareto, que también acumula porcentajes?
   Pista: busca «curva de Lorenz coeficiente de Gini».
3. ¿Cómo se define un **SLA de datos** (*data SLA*) o un **SLO de datos** y en qué se parece al acuerdo de nivel de servicio de un sistema?
   Pista: busca «data SLA SLO freshness».
4. ¿Qué es **Six Sigma** y qué relación tiene con medir la calidad de los datos?
   Pista: busca «Six Sigma DMAIC».

### Para saber más

- [Great Expectations: documentación (inglés)](https://docs.greatexpectations.io) · referencia
- [OpenMetadata: calidad y observabilidad de datos (inglés)](https://docs.open-metadata.org/latest/how-to-guides/data-quality-observability) · referencia
- [«Definir indicadores»: ficha del indicador y calidad de sus datos](https://aaramirez.github.io/definicion-de-indicadores/temario.html) · curso
- [«Ingeniería de datos»: pipelines y cargas](https://aaramirez.github.io/ingenieria-de-datos/) · curso
