---
titulo: "Las etapas del ciclo de vida y los modelos que existen"
curso: "Ciclo de vida y gobierno del dato: de la captura a la eliminación"
posicion: "Capítulo 02 de 16"
url: https://aaramirez.github.io/ciclo-de-vida-del-dato/02-etapas-del-ciclo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Las etapas del ciclo de vida y los modelos que existen

*Gabriela Ferreyra ya sabe por qué las cifras de clientes activos no coinciden, pero para ordenar el trabajo necesita un mapa que todos entiendan: de dónde nace un dato, por dónde pasa y cuándo se destruye. Este capítulo dibuja ese recorrido en siete etapas con la vida de una factura, muestra que el ciclo real tiene bucles y atajos, compara con honestidad los modelos que publican DAMA, el DCC, DataONE y el USGS, y arma la matriz de quién responde en cada etapa en Alimentos Ejemplo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ciclo-de-vida-del-dato/02-etapas-del-ciclo.html.

**Gabriela Ferreyra**, la jefa de datos de **Alimentos Ejemplo**, sabe ya que la diferencia entre 200.000 y 231.500 clientes activos se explica por duplicados y por cuentas dormidas (lo vimos en el capítulo [1](https://aaramirez.github.io/ciclo-de-vida-del-dato/01-el-dato-como-activo.html)). Ahora le piden algo más grande: un plan para todos los datos de la empresa. Para empezar necesita un lenguaje común. Si cada área habla de «los datos» sin decir en qué momento de su vida los mira, nadie se entiende: Comercial piensa en cómo se capturan, Finanzas en cómo se conservan y TI (tecnologías de la información) en dónde se guardan. Este capítulo le da a Gabriela y a ti ese mapa: las **siete etapas** del ciclo de vida de un dato, los modelos que existen para dibujarlo y la matriz de quién responde en cada etapa.

Todo lo que aparece en el curso es sintético: la empresa, sus áreas y sus cifras son inventados para aprender.

## La vida de una factura: de la creación a la trituradora, en siete etapas

Piensa en la factura en papel que tu abuela guardaba en una caja de zapatos. Alguien la **emitió**, la **guardó** en un cajón, la **sacó** cuando hubo que reclamar una garantía, la **copió** a una libreta de cuentas, la **llevó** al archivo del sótano cuando la caja se llenó, la **conservó** el tiempo que mandaba la ley y, pasado ese plazo, la **trituró**. Cada verbo es una etapa de su vida. Con los datos pasa lo mismo, solo que más rápido y con más copias.

> **Imagínalo así.** La caja de zapatos y el sótano. Una factura en papel nace en una impresora, vive en un cajón, se saca de vez en cuando, pasa al archivo del sótano y un día se tritura. Los datos siguen el mismo camino. La diferencia es que el dato no ocupa lugar y se copia sin esfuerzo: la factura digital puede estar a la vez en el ERP (*Enterprise Resource Planning*, planificación de recursos empresariales), en un correo, en una copia de seguridad y en una hoja de cálculo. Por eso la última etapa, la trituradora, es la más olvidada: nadie recuerda cuántas copias hay que triturar.

El **ciclo de vida del dato** (*data lifecycle*) es el recorrido de un dato desde que se crea hasta que se elimina, con todas las etapas por las que pasa. Este curso usa siete, siempre con estos nombres y en este orden:

*Diagrama: **Las siete etapas de la vida de una factura de Alimentos Ejemplo.** En una fila de arriba, de izquierda a derecha: 1 creación o captura (el ERP emite la factura), 2 almacenamiento (base del ERP con copia a las 02:00), 3 uso y compartición (Finanzas, el cliente y la autoridad tributaria) y 4 transformación (carga nocturna al almacén de datos). Una flecha baja a la fila de abajo, que se lee de derecha a izquierda: 5 archivo (facturas de años cerrados, en un almacenamiento lento), 6 retención (10 años en el calendario de ejemplo) y 7 eliminación (borrado seguro con acta), marcada como la etapa que más se olvida.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/02-etapas-del-ciclo.html#02-diagrama-1))

## Creación o captura, almacenamiento, uso y compartición, transformación, archivo, retención y eliminación

Recorramos las siete etapas con la factura de un pedido de Tienda Don José. En cada una anotamos **dónde vive el dato**, **quién lo toca** y **qué puede salir mal**.

**1. Creación o captura** (*creation or capture*). El dato nace: alguien lo teclea, un sensor lo mide o un sistema lo calcula. La factura nace cuando el ERP (*Enterprise Resource Planning*, planificación de recursos empresariales) la emite al despachar el pedido. Lo que se decide aquí lo heredan todas las etapas siguientes: si el cliente quedó mal escrito, viajará mal para siempre. Es el tema del capítulo [3](https://aaramirez.github.io/ciclo-de-vida-del-dato/03-capturar-y-almacenar.html).

**2. Almacenamiento** (*storage*). El dato se guarda en un lugar con un formato: una base de datos del ERP, un archivo, la nube. Importan cuatro cosas: quién puede entrar, cuánto aguanta, cómo se respalda y qué pasa si se cae. La factura está en la base del ERP y tiene una copia completa diaria a las 02:00. También es del capítulo 3.

**3. Uso y compartición** (*use and sharing*). El dato se consulta y se entrega a otros: Finanzas lo suma, el cliente lo recibe por correo, la autoridad tributaria lo pide, el tablero lo cuenta. Es la etapa donde el dato da valor y la que más multiplica las copias. Es el tema del capítulo [4](https://aaramirez.github.io/ciclo-de-vida-del-dato/04-usar-y-transformar.html).

**4. Transformación** (*transformation*). El dato cambia de forma o de sentido: se limpia, se agrega, se convierte de moneda, se combina con otros. La carga de las 02:00 lleva la factura al almacén de datos (*data warehouse*), donde se agrupa por cliente y por mes. El recorrido técnico lo enseña el curso [Ingeniería de datos](https://aaramirez.github.io/ingenieria-de-datos/); aquí interesa que cada transformación deje rastro y no cambie el significado sin avisar.

**5. Archivo** (*archive*). El dato sale del uso diario pero se conserva donde sea barato y se pueda encontrar: facturas de años cerrados en un almacenamiento lento y económico. Se vuelve a leer poco y se necesita igual el día de una auditoría. Es del capítulo [5](https://aaramirez.github.io/ciclo-de-vida-del-dato/05-archivo-retencion-eliminacion.html).

**6. Retención** (*retention*). Es la decisión de cuánto tiempo se guarda y por qué. Pone de acuerdo a la ley, al negocio y al costo. En el calendario de ejemplo del curso, una factura se retiene 10 años desde su emisión; es un plazo **ilustrativo**, y los plazos legales y tributarios reales varían por país y los confirma el área jurídica. A diferencia de las demás, la retención no es un lugar ni una acción: es un **plazo**, y por eso a veces se la confunde con el archivo, que sí es un lugar.

**7. Eliminación** (*disposal*). Cuando vence el plazo, el dato se destruye de forma segura y se deja evidencia de que se hizo. «Borrar» un archivo no es destruir el dato: quedan copias de seguridad, réplicas, informes y hojas de cálculo. Hay guías para destruir medios, como la **NIST SP 800-88** (*Special Publication*, publicación especial; Rev. 2, 2025) de sanitización de medios, del **NIST** (*National Institute of Standards and Technology*, instituto de normas de Estados Unidos); la usaremos en el capítulo 5.

El primer laboratorio es la plantilla del recorrido, la misma que usarán los capítulos 4 y 5: elige un dato y muévelo por las siete etapas.

> **Laboratorio interactivo: El viaje de un dato por las siete etapas**
>
> Elige el dato que viaja (un pedido, una factura, la ficha de un cliente o una lectura de sensor) y llévalo por las siete etapas: haz clic en una etapa, usa los botones o arrastra la etiqueta «el dato». En cada parada verás en qué sistema vive, qué área responde y cuál es el riesgo de esa etapa. Prueba la última etapa con cada dato: mira qué cambia en el plazo de retención de uno a otro.
>
> Haz clic en una etapa, usa los botones o arrastra la etiqueta «el dato» hasta otra etapa. Los sistemas y las áreas son los de Alimentos Ejemplo (empresa ficticia, datos sintéticos). Los plazos de retención son los del calendario ilustrativo de `plazos-ejemplo.csv`: los plazos legales reales varían por país y los confirma el área jurídica.
>
> Se usa en la página: https://aaramirez.github.io/ciclo-de-vida-del-dato/02-etapas-del-ciclo.html#02-lab-1

*Una nota sobre los nombres.* No todos los autores usan siete etapas ni las llaman igual, y en la sección de los modelos lo verás con detalle. Aquí las siete son una **herramienta para conversar**, no la verdad revelada. Elegimos separar archivo, retención y eliminación porque, en las empresas, son las tres etapas que más se confunden y las que más cuestan cuando se olvidan.

## El ciclo no es una línea: bucles, atajos y datos que nunca llegan al final

Dibujada como una fila de siete cajas, la vida de un dato parece una línea recta. La realidad es menos prolija, y conviene saberlo para no esperar de ella lo que no da:

- **Bucles.** El dato se usa, se transforma y se vuelve a usar muchas veces. Una cifra de ventas se agrega por mes, se corrige por devoluciones, se vuelve a agregar por región. La parte de la vida donde más cambia el dato es un ir y venir entre uso y transformación.
- **Atajos.** No todo dato pasa por todas las etapas. Un archivo temporal que se crea para una carga y se borra a los dos días va del almacenamiento directo a la eliminación, sin archivo ni calendario. Está bien, siempre que alguien lo haya decidido.
- **Reactivaciones.** Un dato archivado puede volver al uso: una auditoría pide las facturas de hace seis años, o un análisis necesita la historia de una década. El archivo no es una tumba, y por eso debe poder encontrarse.
- **Datos que nunca llegan al final.** Es lo más común y lo más caro. Nadie decidió su plazo, nadie sabe de quién son, y siguen en el sistema «por si acaso». Son los datos de clientes que dejaron de comprar hace diez años y las hojas de cálculo de un empleado que ya no trabaja aquí. Cuando llegue la pregunta «¿cuántos datos personales guardamos?», nadie podrá responderla.

*Diagrama: **El ciclo no es una línea recta.** Las siete etapas en una fila: crear, guardar, usar, transformar, archivar, retener y eliminar. Un bucle de ida y vuelta entre usar y transformar: se transforma y se vuelve a usar. Una flecha punteada de archivar a usar: una auditoría pide la factura de hace años. Un atajo, también punteado, de guardar a eliminar: los datos temporales que se borran sin archivarse. Arriba a la derecha, un recuadro de advertencia: los datos que nunca llegan al final porque nadie decidió su plazo y siguen «por si acaso».* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/02-etapas-del-ciclo.html#02-diagrama-2))

La consecuencia práctica es que gobernar el ciclo de vida no es vigilar una línea de montaje. Es asegurarse de que **cada dato tenga decidido su camino**, incluido el de los atajos, y que ninguno se quede olvidado a mitad de camino.

## El ciclo en DAMA-DMBOK: planificar, diseñar y habilitar, crear u obtener, mantener, usar, mejorar y retirar

**DAMA International** (*Data Management Association*, la asociación profesional de gestión de datos) publica el **DMBOK** (*Data Management Body of Knowledge*, cuerpo de conocimiento de la gestión de datos), cuya segunda edición (DMBOK2, revisada en 2024) es la referencia más citada del tema; el capítulo [6](https://aaramirez.github.io/ciclo-de-vida-del-dato/06-dama-dmbok.html) lo presenta completo. Dentro de él, el **ciclo de vida de la gestión de datos** se describe, según la lectura habitual de esa edición, con siete actividades:

1. **Planificar** (*Plan*): decidir antes de que exista el dato qué datos se necesitan, para qué y con qué reglas.
2. **Diseñar y habilitar** (*Design & Enable*): modelar el dato y preparar los sistemas que lo van a recibir.
3. **Crear u obtener** (*Create / Obtain*): generar el dato o recibirlo de afuera.
4. **Mantener** (*Store / Maintain*): guardarlo, protegerlo y mantenerlo al día.
5. **Usar** (*Use*): emplearlo para producir valor.
6. **Mejorar** (*Enhance*): enriquecerlo, limpiarlo, derivar datos nuevos.
7. **Retirar** (*Dispose*): eliminar los datos que ya no se necesitan.

Fíjate en dos diferencias con nuestras siete etapas. La primera: **DAMA empieza antes de que el dato exista**, con planificar y diseñar. La idea es que el ciclo de vida no es solo lo que le pasa al dato, también es lo que se decide antes de crearlo. La segunda: **no tiene una etapa propia de archivo ni de retención**. El archivo se considera parte de mantener, y la retención es una decisión que se toma al planificar y diseñar. Además, DAMA dibuja tres actividades que atraviesan todas las etapas: los **metadatos** (*metadata*, los datos que describen a los datos), la **calidad del dato** (*data quality*, qué tan bien sirve para el uso que se le da) y el **riesgo y la seguridad** (*risk and security*, qué puede salir mal y cómo se protege el dato).

*Diagrama: **El ciclo de vida de DAMA en siete actividades.** Siete cajas en fila: planificar, diseñar y habilitar, crear u obtener, mantener, usar, mejorar y retirar. Las dos primeras se agrupan bajo «antes de que exista el dato»; de la tercera a la sexta, «con el dato vivo», con una flecha curva de mejorar de vuelta a usar; la última marca el fin. Debajo, una banda indica las actividades transversales que recorren todas las etapas: metadatos, calidad del dato, riesgo y seguridad.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/02-etapas-del-ciclo.html#02-diagrama-3))

Una precaución sobre las fuentes: el DMBOK 2 es un libro de pago, y lo que aquí se resume sigue la descripción que circula del ciclo y su figura. Como el texto oficial es de pago, los nombres en inglés son los que circulan en la bibliografía y en los materiales de formación. Antes de citar el ciclo o su agrupación en un documento formal, contrástalo con el ejemplar del libro y con las correcciones que publique [DAMA](https://dama.org).

## Otros modelos: el ciclo de curación del DCC, DataONE, el ciclo de datos científicos del USGS y la gestión del ciclo de vida de la información

DAMA nació para las empresas. Otros modelos nacieron en la ciencia y en el almacenamiento, y miran el mismo dato con otro énfasis:

- **El ciclo de curación del DCC** (*DCC Curation Lifecycle Model*). El **DCC** (*Digital Curation Centre*, centro británico de curación digital) lo publicó Sarah Higgins en 2008 en el *International Journal of Digital Curation*. La **curación** (*curation*) es el cuidado de los datos para que sigan siendo útiles y entendibles con los años. El modelo pone los datos al centro y alrededor cuatro acciones de todo el ciclo (describir, planificar la preservación, vigilar a la comunidad y curar y preservar), y una secuencia que va de *conceptualizar*, *crear o recibir*, *valorar y seleccionar*, *ingresar*, *preservar*, *almacenar*, *acceder, usar y reutilizar* y *transformar*. Tiene además acciones ocasionales, como *eliminar*, *revalorar* y *migrar* de formato.
- **DataONE** (*Data Observation Network for Earth*, red de observación de datos para la Tierra) propone para los datos de investigación ocho etapas: planificar, recolectar, asegurar (la calidad), describir, preservar, descubrir, integrar y analizar. Su preocupación es que otros investigadores **encuentren y reutilicen** los datos.
- **El ciclo de datos científicos del USGS** (*Science Data Lifecycle Model*). El **USGS** (*United States Geological Survey*, Servicio Geológico de Estados Unidos) lo publicó en 2014 con seis etapas: planificar, adquirir, procesar, analizar, preservar y publicar o compartir, y tres actividades transversales: describir, gestionar la calidad y respaldar y proteger.
- **La gestión del ciclo de vida de la información** (**ILM**, *Information Lifecycle Management*). Es un enfoque de almacenamiento, popularizado a comienzos de los años 2000 por la industria y la asociación **SNIA** (*Storage Networking Industry Association*): la información pierde valor de uso con el tiempo, así que se mueve de almacenamiento rápido y caro a lento y barato. Su preocupación no es la calidad ni el significado, sino **dónde guardar cada dato según su edad y su valor**.

*Diagrama: **Cuatro modelos contra las siete etapas del curso.** Una tabla con las siete etapas en las filas y cuatro modelos en las columnas: DAMA-DMBOK, DCC, DataONE y USGS. Cada celda dice con qué nombre el modelo llama a esa etapa y si la tiene (círculo lleno), la tiene en parte (medio círculo) o no la nombra (círculo vacío). DAMA y el DCC cubren casi todas; DataONE y USGS, pensados para la ciencia, no nombran la retención ni la eliminación, y tienen el almacenamiento solo de forma parcial.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/02-etapas-del-ciclo.html#02-diagrama-4))

El segundo laboratorio te deja comparar los modelos etapa por etapa.

> **Laboratorio interactivo: Cuatro modelos, un mismo dato**
>
> Elige un modelo (DAMA-DMBOK, DCC, DataONE o USGS) y mira cómo reparte las siete etapas del curso: con qué nombre llama a cada una y si la tiene entera, en parte o no la nombra. Haz clic en una fila para leer qué significa esa etapa. Verás que DataONE y el USGS no tienen retención ni eliminación, y que DAMA y el DCC sí hablan de retirar el dato (el DCC, como acción ocasional).
>
> Las siete filas son las etapas de este curso. En cada una verás cómo la llama el modelo elegido, o que no la nombra. Haz clic en una fila para leer qué significa. Los nombres de las etapas de cada modelo están en inglés, como los publican sus autores; los resúmenes son nuestros. El libro del DMBOK 2 es de pago: contrasta su lista de actividades con el ejemplar.
>
> Se usa en la página: https://aaramirez.github.io/ciclo-de-vida-del-dato/02-etapas-del-ciclo.html#02-lab-2

### Práctica (en el navegador): Compara los modelos en sus fuentes públicas

No necesitas registrarte. Abre en pestañas separadas la página del [modelo de curación del DCC](https://www.dcc.ac.uk/guidance/curation-lifecycle-model), el [Science Data Lifecycle Model del USGS](https://pubs.usgs.gov/publication/ofr20131265) (informe OFR 2013-1265, *Open-File Report*, «informe de archivo abierto» del USGS) y la página de [mejores prácticas por etapa del ciclo de vida de DataONE](https://dataoneorg.github.io/Education/bestpractices/).

1. En el DCC, localiza el dibujo del modelo y cuenta cuántas acciones hay en su secuencia y cuántas son «ocasionales».
2. En el informe del USGS, busca el diagrama de las etapas y anota cuáles son las actividades transversales.
3. En la página de DataONE, mira las etapas del ciclo de vida por las que se organizan sus mejores prácticas y anota cuántas son.
4. Vuelve al laboratorio «Cuatro modelos, un mismo dato» y comprueba tus anotaciones contra lo que dice cada modelo.

**Qué observar:** qué etapa te cuesta ubicar en cada modelo y cuál no existe ni en DataONE ni en el USGS (la eliminación y la retención). El DCC sí la nombra, pero como acción ocasional (*Dispose*) y no como etapa de la secuencia. Piensa por qué: un conjunto de datos científicos casi nunca se destruye, y en una empresa sí debe destruirse en algún momento. Observa también que los autores no siempre llaman «ciclo de vida» al mismo conjunto de cosas.

## Qué comparten todos y qué cambia según quien los dibuja: gobierno, curación o almacenamiento

Si pones los cuatro modelos y el ILM en una mesa, aparecen dos cosas. **Lo que comparten**: todos empiezan en una fase de crear o recolectar, tienen un uso y alguna forma de conservar, y casi todos reconocen que hay **actividades transversales** que no son una etapa sino una preocupación constante: describir el dato (metadatos), cuidar su calidad y protegerlo. Todos aceptan que el dato **nace, se usa, se cambia y debe poder morir**, aunque algunos no dibujen la muerte.

**Lo que cambia es el énfasis**, que depende de quién dibuja y para qué:

| Mirada | Modelo típico | Qué le preocupa | Qué deja en segundo plano |
|---|---|---|---|
| **Gobierno** | DAMA-DMBOK | Quién decide, con qué reglas, con qué calidad y a qué riesgo | El detalle de cómo preservar a largo plazo |
| **Curación** | DCC, DataONE, USGS | Que el dato se entienda y se pueda reutilizar dentro de cincuenta años | Que el dato deba destruirse (el DCC lo nombra solo como acción ocasional; DataONE y el USGS no) |
| **Almacenamiento** | ILM | Dónde guardar cada dato, a qué costo, según su edad | El significado, la calidad y la propiedad |

Ninguno es «el correcto». Para una empresa como Alimentos Ejemplo, el de DAMA es el que mejor encaja (porque habla de decidir y de retirar), y de los otros se toman prestadas ideas: de los modelos de curación, la idea de que sin descripción un dato guardado se vuelve ilegible; del ILM, la de mover los datos viejos a un almacenamiento más barato. Por eso este curso usa siete etapas propias, que mezclan lo útil de cada mirada, y las compara siempre con las de DAMA.

> **En la práctica.** Cada etapa tiene herramientas conocidas, que se mencionan aquí solo como ejemplos públicos del mercado. En la **creación**: los formularios de las aplicaciones, el ERP y el CRM (*Customer Relationship Management*, gestión de la relación con clientes, el sistema de los vendedores). En el **almacenamiento**: bases de datos como PostgreSQL, y almacenamiento de objetos en la nube. En el **uso**: los tableros de herramientas como Power BI, Tableau o Looker. En la **transformación**: orquestadores y herramientas como Airflow o dbt, que enseña el curso [Ingeniería de datos](https://aaramirez.github.io/ingenieria-de-datos/). En el **archivo**: los niveles fríos del almacenamiento en la nube, más lentos y más baratos. En la **retención**: un calendario de conservación y, en algunas empresas, un sistema de gestión de documentos. En la **eliminación**: procedimientos de borrado seguro con acta. En el curso, el capítulo [16](https://aaramirez.github.io/ciclo-de-vida-del-dato/16-tecnologia-del-gobierno.html) ordena las herramientas de gobierno por familias.

## Quién es responsable en cada etapa: una matriz de etapas y áreas de Alimentos Ejemplo

Un mapa de etapas sirve para algo muy concreto: **repartir responsabilidades**. Si el ciclo tiene siete etapas y la empresa tiene veinte áreas, hay que saber quién responde de cada una. La matriz siguiente es un ejemplo para Alimentos Ejemplo con las áreas que más intervienen. Un círculo lleno es quien **responde** (principal) y uno vacío, quien **participa**.

*Diagrama: **Quién responde en cada etapa.** Una matriz con las siete etapas en las filas y seis áreas en las columnas: Comercial, Finanzas, Operaciones, TI, la oficina de datos y Jurídico. Un círculo lleno marca a quien responde; uno vacío, a quien participa. La creación es de Comercial; el almacenamiento, de TI; el uso, de Comercial, Finanzas y Operaciones; la transformación, de la oficina de datos y TI; el archivo, de TI; la retención, de Jurídico y la oficina de datos; y la eliminación, de TI y la oficina de datos.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/02-etapas-del-ciclo.html#02-diagrama-5))

Tres lecciones de la matriz. **Primera:** casi ninguna etapa es de un solo equipo, y en la mitad aparecen la oficina de datos de Gabriela y TI. **Segunda:** la responsabilidad por la **retención** es de Jurídico y de la oficina de datos, no de TI, aunque TI sea quien guarde. TI es el **custodio** (*data custodian*) que ejecuta sobre los sistemas, y no decide cuánto tiempo vive cada dato. **Tercera:** el negocio es dueño del dato en las etapas de creación y uso: quien genera una factura o un pedido es quien responde de que nazca bien. Los nombres exactos de esos roles (**dueño del dato**, **custodio** y ***data steward***) se definen en el capítulo [7](https://aaramirez.github.io/ciclo-de-vida-del-dato/07-roles-y-politicas.html), y la tabla de quién decide qué (la matriz **RACI**: quién ejecuta, quién rinde cuentas, a quién se consulta y a quién se informa) también.

La idea de fondo cabe en una frase de Gabriela, que usará en el comité: «Para cada dato importante quiero poder responder siete preguntas, una por etapa: dónde nace, dónde se guarda, quién lo usa, cómo cambia, cuándo se archiva, cuánto se conserva y quién lo borra». La mayoría de las empresas contesta bien las tres primeras. El resto del curso trata de contestar las otras cuatro.

La idea clave: **Todos los modelos de ciclo de vida describen lo mismo con distinto énfasis: el dato nace, se usa, se cambia y debe poder morir.**

### Pruébate

- **¿Cuáles son las siete etapas del ciclo de vida del dato de este curso, en orden?**
  Respuesta: Creación o captura, almacenamiento, uso y compartición, transformación, archivo, retención y eliminación.
- **¿En qué se diferencian el archivo y la retención?**
  Respuesta: El archivo es un lugar (donde se guardan los datos que ya no se usan a diario pero se deben poder encontrar). La retención es un plazo: cuánto tiempo se guarda cada dato y por qué.
- **¿Por qué el ciclo real «no es una línea»? Da dos ejemplos.**
  Respuesta: Porque hay bucles (el dato se usa, se transforma y se vuelve a usar), atajos (un archivo temporal se borra sin archivarse), reactivaciones (un dato archivado vuelve a usarse en una auditoría) y datos que nunca llegan al final porque nadie decidió su plazo.
- **¿Qué dos diferencias tiene el ciclo de DAMA frente a las siete etapas del curso?**
  Respuesta: Empieza antes de que el dato exista (planificar y diseñar y habilitar), y no tiene etapas propias de archivo ni de retención: el archivo va dentro de mantener, y la retención se decide al planificar y diseñar.
- **¿Por qué DataONE y el USGS no hablan de eliminar datos y el DCC solo la nombra como acción ocasional?**
  Respuesta: Porque nacieron para datos científicos, que se quieren preservar y reutilizar mucho tiempo. En una empresa, además, hay datos que deben destruirse por ley o por riesgo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. En el almacenamiento en frío de la nube, ¿por qué algunos niveles cobran por cada lectura o tardan horas en entregar un dato, y qué conviene comprobar antes de archivar allí facturas que una auditoría podría pedir?
   Pista: busca «archive storage retrieval time retrieval fee».
2. ¿Qué es una **cinta de respaldo** (*tape*) y por qué todavía se usa para archivar datos?
   Pista: busca «LTO tape archivo de datos».
3. ¿Qué es la **sanitización de medios** y qué quiere decir que un disco se «purga»?
   Pista: busca «NIST SP 800-88 clear purge destroy».
4. ¿Qué es la **gestión de documentos y registros** (*records management*) y en qué se parece al ciclo de vida del dato?
   Pista: busca «records management ISO 15489».
5. ¿Qué es la **preservación digital** y por qué un archivo guardado puede volverse ilegible con los años?
   Pista: busca «preservación digital obsolescencia de formatos».

### Para saber más

- [Higgins, S. (2008): The DCC Curation Lifecycle Model, International Journal of Digital Curation (inglés)](https://ijdc.net/ijdc/article/view/48) · referencia
- [DCC: el modelo del ciclo de curación (inglés)](https://www.dcc.ac.uk/guidance/curation-lifecycle-model) · referencia
- [USGS: The Science Data Lifecycle Model, informe OFR 2013-1265 (inglés)](https://pubs.usgs.gov/publication/ofr20131265) · referencia
- [DataONE (inglés)](https://www.dataone.org) · referencia
- [DataONE: mejores prácticas por etapa del ciclo de vida (inglés)](https://dataoneorg.github.io/Education/bestpractices/) · referencia
- [DAMA International (inglés)](https://dama.org) · referencia
- [SNIA: la asociación de almacenamiento y el ILM (inglés)](https://www.snia.org) · referencia
- [«Ingeniería de datos»: el recorrido técnico de los datos](https://aaramirez.github.io/ingenieria-de-datos/) · curso hermano
