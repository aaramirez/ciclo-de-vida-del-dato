---
titulo: "Qué es un dato y por qué es un activo de la empresa"
curso: "Ciclo de vida y gobierno del dato: de la captura a la eliminación"
posicion: "Capítulo 01 de 16"
url: https://aaramirez.github.io/ciclo-de-vida-del-dato/01-el-dato-como-activo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Qué es un dato y por qué es un activo de la empresa

*Un lunes de diciembre de 2026, Valeria Saavedra, directora financiera de Alimentos Ejemplo, presenta 200.000 clientes activos y Marcela Bustos, la gerenta comercial, presenta 231.500. Las dos cifras son honestas y vienen de sistemas que funcionan. Gabriela Ferreyra, la jefa de datos, tiene que explicar la diferencia. Este capítulo parte de ese problema para distinguir dato, información y conocimiento, ver dónde nacen los datos de una empresa, entender por qué son un activo que casi nunca figura en el balance, y dejar instalado en tu computadora el proyecto con el que practicarás todo el curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ciclo-de-vida-del-dato/01-el-dato-como-activo.html.

**Gabriela Ferreyra** es la jefa de datos y gobierno del dato de **Alimentos Ejemplo**, un fabricante ficticio de alimentos envasados que vende 100 millones de dólares al año. Esta semana le llegó un problema muy corriente. En el tablero «Ventas · noviembre 2026», que mantiene Tomás Quintero, la tarjeta «Clientes activos» dice **200.000**. En la reunión comercial, Marcela Bustos mostró una diapositiva que dice **231.500**. Valeria, la directora financiera, quiere saber cuál es la cierta antes del comité. Ninguna de las dos mintió. Este capítulo explica qué es un dato, de dónde salen los que usa la empresa, por qué valen dinero y por qué una diferencia de 31.500 clientes es una señal de que a los datos les falta cuidado. Al final instalas `cvd-ejemplo`, el pequeño proyecto con los datos de la empresa que usaremos capítulo tras capítulo, y miras con él la tabla de clientes.

Todo lo que aparece en el curso es **sintético**: la empresa, sus clientes y sus cifras son inventados para aprender, y los errores de los archivos están sembrados a propósito.

## La despensa y el recibo: un dato suelto no sirve, un dato con contexto sí

Imagina que abres la despensa de tu casa y encuentras un papel que dice solamente «48,50». No sabes si es un precio, un peso, una fecha o un número de teléfono incompleto. Ahora imagina el recibo del supermercado: «Arvejas en conserva, 2 unidades, US$48,50, 15 de noviembre». Es el mismo número, pero ahora dice qué es, cuánto, de qué cosa y cuándo. Con el recibo puedes decidir si compraste caro. Con el papel suelto no puedes decidir nada.

> **Imagínalo así.** La despensa y el recibo. Un **dato** (*data*) es un hecho registrado: un número, una palabra, una fecha. Suelto, es como el papel que dice «48,50»: existe, pero no dice nada. El mismo dato con su contexto (qué mide, de quién, cuándo, en qué unidad) es como el recibo: sirve para decidir. La palabra clave es **contexto**: el dato no vale por sí mismo, vale por lo que se puede hacer cuando se sabe qué significa.

Esta idea sencilla explica la mitad de los problemas de datos de cualquier empresa. Los datos se guardan, se copian y se mueven, y en cada movimiento puede perderse el contexto: el campo se llama `estado` y nadie sabe si es «activo según facturas» o «activo según el vendedor». En este curso llamaremos **metadatos** (*metadata*) a ese contexto: los datos sobre los datos. Son el recibo que acompaña al número. Los capítulos [12](https://aaramirez.github.io/ciclo-de-vida-del-dato/12-metadatos-catalogo-linaje.html) y siguientes los desarrollan.

## Dato, información y conocimiento: la pirámide DIKW y sus críticas

Entre «un número» y «una decisión» hay escalones. Una forma muy usada de ordenarlos es la **pirámide DIKW** (*Data, Information, Knowledge, Wisdom*, dato, información, conocimiento, sabiduría). La idea es que cada nivel se construye sobre el de abajo y le agrega algo:

- El **dato** (*data*) es el hecho suelto: «83.300».
- La **información** (*information*) es el dato con contexto: «83.300 pedidos en noviembre de 2026».
- El **conocimiento** (*knowledge*) es información entendida y aplicable: con unos 230 pedidos por hora entre las 7:00 y las 19:00 entra un pedido cada 16 segundos, así que si la bodega se atrasa diez minutos se acumulan casi 40 pedidos.
- La **sabiduría** (*wisdom*) es usar ese conocimiento con juicio para decidir: ¿abrimos un segundo turno, limitamos pedidos o cambiamos el horario de corte?

*Diagrama: **La pirámide DIKW con un ejemplo de Alimentos Ejemplo.** De abajo hacia arriba: el dato «83.300»; la información «83.300 pedidos en noviembre de 2026»; el conocimiento «con 230 pedidos por hora entra uno cada 16 segundos y la bodega no puede atrasarse»; la sabiduría, decidir si se abre un segundo turno. Entre un peldaño y el siguiente, una flecha lleva lo que se agrega: contexto, comprensión y juicio.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/01-el-dato-como-activo.html#01-diagrama-1))

El segundo laboratorio te pide ubicar doce enunciados de la empresa en cada escalón y ver qué le falta a cada uno para subir al siguiente.

> **Laboratorio interactivo: ¿Dato, información o conocimiento?**
>
> Lee cada enunciado de Alimentos Ejemplo y elige su escalón. Al responder, el laboratorio te muestra por qué es lo que es y qué le falta para subir un escalón: un número suelto necesita contexto, una información necesita una explicación, un conocimiento necesita una decisión con juicio. Puedes saltar entre los doce enunciados con los números y empezar de nuevo.
>
> Elige el escalón de cada enunciado de Alimentos Ejemplo (empresa ficticia, cifras sintéticas). Al responder, el laboratorio dice qué le falta al enunciado para subir un escalón. Hay enunciados de dato, de información y de conocimiento; la pirámide completa tiene un cuarto escalón, la sabiduría, que el capítulo explica.
>
> Se usa en la página: https://aaramirez.github.io/ciclo-de-vida-del-dato/01-el-dato-como-activo.html#01-lab-2

Conviene conocer de dónde viene la pirámide y por qué se discute. El esquema se asocia con Russell Ackoff, que lo describió en un artículo de 1989 titulado «From data to wisdom» (*Journal of Applied Systems Analysis*), y a menudo se recuerdan unos versos de T. S. Eliot de 1934 («¿Dónde está la sabiduría que hemos perdido en conocimiento? ¿Dónde está el conocimiento que hemos perdido en información?»). Ackoff separaba además un escalón más, la comprensión (entender por qué y cómo se relacionan las cosas). En la figura de este curso, para no sumar un quinto peldaño, esa comprensión es lo que se agrega al pasar de información a conocimiento, y la sabiduría agrega juicio. Dos revisiones académicas conocidas son la de Jennifer Rowley (2007, «The wisdom hierarchy: representations of the DIKW hierarchy», *Journal of Information Science*), que encontró que los libros de texto definen los escalones de maneras distintas y a veces contradictorias, y la de Martin Frické (2009, «The knowledge pyramid: a critique of the DIKW hierarchy», en la misma revista), que cuestiona que el conocimiento nazca simplemente de acumular datos e información.

Las críticas importan porque protegen de una lectura demasiado ingenua. Primero, **la frontera entre escalones es borrosa**: el enunciado «Tienda Don José compró por última vez el 15 de noviembre» es información para quien tiene la tabla de clientes y puede ser un dato suelto dentro de otra tabla. Segundo, **la pirámide sugiere una escalera de una sola dirección**, y en la práctica el conocimiento que ya tienes decide qué datos recoges: Gabriela no mide «clientes activos» al azar, lo mide porque sabe que de ahí sale la facturación. Tercero, **la sabiduría casi nunca se puede automatizar ni medir**: nadie tiene una tabla de «sabiduría» en sus bases de datos. En este curso usamos la pirámide como una **brújula** y no como una ley: sirve para preguntar «¿esto es un número suelto o ya sé qué significa y qué decisión sostiene?».

## Dónde nacen los datos: ERP, CRM, punto de venta, sensores y formularios

Un dato siempre **nace** en algún sistema. En Alimentos Ejemplo nacen en cinco lugares, y cada uno los guarda para su propio trabajo:

- El **ERP** (*Enterprise Resource Planning*, planificación de recursos empresariales) es el sistema que lleva las facturas, el inventario, las compras y la nómina. Es la fuente del dinero: lo que se factura se registra aquí. El curso de [Sistemas ERP](https://aaramirez.github.io/sistemas-erp/01-de-las-hojas-al-sistema-unico.html) lo explica a fondo.
- El **CRM** (*Customer Relationship Management*, gestión de la relación con clientes) es el sistema de los vendedores: clientes, contactos y oportunidades de venta. Es la fuente de la relación comercial. Está explicado en el curso de [Sistemas CRM](https://aaramirez.github.io/sistemas-crm/01-que-es-un-crm.html).
- El **punto de venta** (*point of sale*, POS) es la caja de las dos tiendas de fábrica y la app de preventa con la que los vendedores toman pedidos. Registra la venta en el momento y con lo mínimo para cobrar rápido.
- La **tienda en línea** (`alimentos-ejemplo.test`) recoge datos con un **formulario** (*form*) web que el propio cliente llena.
- Los **sensores** (*sensors*) de la planta miden la temperatura y el peso en la línea de envasado, varias veces por segundo, sin que nadie teclee nada.

*Diagrama: **De dónde salen los datos de Alimentos Ejemplo.** A la izquierda, cinco fuentes: el ERP (facturas, inventario, compras), el CRM (clientes y oportunidades), el punto de venta y la preventa (ventas del mostrador y pedidos), la tienda en línea (formularios) y los sensores de planta (temperatura y peso). Todas llegan al almacén de datos (*data warehouse*, el lugar donde se reúnen copias de los datos de varios sistemas para analizarlos juntos) mediante una carga a las 02:00, y de allí salen tres consumidores: el tablero «Ventas · noviembre 2026», el informe «Cierre mensual de Finanzas» y el modelo «Riesgo de abandono». Cada flecha es una copia del dato.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/01-el-dato-como-activo.html#01-diagrama-2))

Nota el patrón: **un mismo cliente puede estar en cuatro de estos sistemas**, y cada uno lo guarda a su manera. El almacén de datos de la figura se construye con las técnicas del curso [Ingeniería de datos](https://aaramirez.github.io/ingenieria-de-datos/02-fuentes-e-ingesta.html), y aquí nos interesa quién responde por lo que llega. El primer laboratorio te muestra el caso más famoso de la empresa, el de Tienda Don José.

> **Laboratorio interactivo: El mismo cliente, cuatro sistemas**
>
> Elige un cliente de Alimentos Ejemplo y mira cómo lo guarda cada sistema: el ERP, el CRM, el punto de venta y el formulario web. Las filas son reales del archivo `clientes-ejemplo.csv`. Activa «Marcar lo que difiere del ERP» y verás en qué campos se contradicen las versiones: el nombre, el correo, el número fiscal o la ciudad. Prueba con los tres clientes y compara cuál tiene más desacuerdos.
>
> Los registros son filas reales del archivo `clientes-ejemplo.csv` del curso (200 registros, datos sintéticos de Alimentos Ejemplo). Los cuatro sistemas guardan al mismo cliente: no hay un registro «verdadero» de antemano, solo cuatro versiones.
>
> Se usa en la página: https://aaramirez.github.io/ciclo-de-vida-del-dato/01-el-dato-como-activo.html#01-lab-1

Fíjate en lo que muestra el laboratorio con Tienda Don José: el ERP la llama «Tienda Don José», el CRM «Tienda «Don José»», el punto de venta «Cdad. J. José» y la web «Don José SA». El CRM no tiene el número fiscal, el correo del punto de venta es otro y la web puso otra ciudad. Ningún sistema se equivocó según sus propias reglas. El problema empieza cuando alguien tiene que contar **cuántos clientes** hay, y es el tema del capítulo [11](https://aaramirez.github.io/ciclo-de-vida-del-dato/11-datos-maestros.html).

*Esta sección tiene código; si no programas, lee el primer párrafo de la práctica y salta al laboratorio.*

El proyecto `cvd-ejemplo` trae esa tabla de clientes y todos los datos del curso. Es un proyecto de Python que usa solo la biblioteca estándar: no necesitas cuentas ni instalar nada más que Python 3.11 o más nuevo. **Este es el único capítulo que explica cómo descargarlo y prepararlo**; los demás remiten aquí y al `README.md` del proyecto, que manda si algo difiere.

### Práctica (en la terminal): Descarga cvd-ejemplo y perfila la tabla de clientes

Son cuatro pasos: comprobar Python, descargar y descomprimir el proyecto, abrir una terminal dentro de la carpeta `cvd-ejemplo` y perfilar la tabla de clientes. Abre una terminal en una carpeta de trabajo (por ejemplo, Documentos) y comprueba primero que tienes Python:

```
# Windows (PowerShell)
python --version

# macOS y Linux
python3 --version
```

Si el número empieza por 3.11 o más (3.12, 3.13), sigue. Si no, instala Python desde la página oficial. Descarga y descomprime el proyecto en una carpeta de trabajo:

```
# Windows (PowerShell)
Invoke-WebRequest https://aaramirez.github.io/ciclo-de-vida-del-dato/cvd-ejemplo.zip -OutFile cvd-ejemplo.zip
Expand-Archive cvd-ejemplo.zip -DestinationPath .

# macOS y Linux
curl -L -o cvd-ejemplo.zip https://aaramirez.github.io/ciclo-de-vida-del-dato/cvd-ejemplo.zip
unzip cvd-ejemplo.zip
```

Entra a la carpeta y comprueba que el programa responde (en macOS y Linux, usa `python3` si `python` no existe):

```
# Windows (PowerShell)
cd cvd-ejemplo
python -m cvd --help

# macOS y Linux
cd cvd-ejemplo
python3 -m cvd --help
```

Ahora perfila la tabla de clientes. Un **perfilado** (*data profiling*) es una primera lectura de una tabla: cuántos registros tiene, cuántas casillas están vacías y qué valores se repiten. Lo harás con `python -m cvd perfil clientes-ejemplo.csv`; si prefieres, abre `datos/clientes-ejemplo.csv` (un archivo **CSV**, *Comma-Separated Values*, valores separados por comas) en tu hoja de cálculo y mira lo mismo a ojo.

```
# Windows (PowerShell)
python -m cvd perfil clientes-ejemplo.csv

# macOS y Linux
python3 -m cvd perfil clientes-ejemplo.csv
```

1. Anota cuántos registros y cuántas columnas tiene la tabla, y de qué sistemas vienen.
2. Mira la columna «vacíos» y anota las tres columnas con más casillas sin llenar.
3. Mira la columna `region`: ¿cuántos valores distintos tiene y cuántos debería tener?
4. Abre el CSV y busca el teléfono `555-050-9938`: ¿cuántas filas hay, de qué sistema es cada una y cómo se llama el cliente en cada una?

**Qué observar:** la tabla tiene 200 registros y 17 columnas, y vienen de cuatro sistemas: ERP 102, CRM 78, punto de venta 10 y web 10. Hay 12 correos vacíos, 8 teléfonos vacíos y 13 números fiscales vacíos, y la columna `notas` está vacía en el 95,5 % de los registros. `region` tiene 7 valores distintos cuando la empresa solo tiene tres regiones (Norte, Centro y Sur): también están «centro», «norte», «sur» y «Nrte», escritos a mano. Cada fila significa algo distinto según su sistema: una factura emitida en el ERP, una cuenta de un vendedor en el CRM, un cliente de mostrador en el punto de venta o un registro hecho por el propio cliente en la web. Y Tienda Don José aparece en cuatro filas (todas con el teléfono `555-050-9938`) con cuatro nombres: del ERP, del CRM, del punto de venta y de la web. Los archivos de `datos/` son una **muestra con más problemas a propósito**: no extrapoles sus porcentajes a la empresa entera (los 231.500 de Marcela son otra cosa).

## Estructurados, semiestructurados y no estructurados: una factura, un JSON y un correo

No todos los datos tienen la misma forma, y la forma decide cuánto cuesta usarlos. Se suele hablar de tres:

- Los **datos estructurados** (*structured data*) caben en una tabla con columnas fijas, como una factura: número, cliente, total. Cada dato tiene su casilla y todos los registros tienen las mismas casillas. Es lo que guardan el ERP y el CRM, y se consulta fácilmente con **SQL** (*Structured Query Language*, lenguaje de consulta estructurado, el de las bases de datos, que enseña el curso de [Bases de datos](https://aaramirez.github.io/bases-de-datos/01-por-que-una-base-de-datos.html)).
- Los **datos semiestructurados** (*semi-structured data*) tienen campos con nombre pero no una forma rígida. El ejemplo más común es **JSON** (*JavaScript Object Notation*, formato de texto para datos, definido en la norma [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259); un **RFC**, *Request for Comments*, «solicitud de comentarios», es el tipo de documento con el que se publican los estándares de Internet): un pedido de la tienda en línea puede traer el cliente, las cajas y una nota, y otro pedido puede traer campos distintos. Se encuentran en los archivos y en las conexiones entre sistemas.
- Los **datos no estructurados** (*unstructured data*) no siguen ningún esquema: un correo de un cliente, un PDF escaneado, una grabación de una llamada, una foto de la línea de envasado. El significado está en el texto o en la imagen, y para analizarlo hacen falta personas o modelos de **inteligencia artificial** (IA, *artificial intelligence*, programas que aprenden de ejemplos para reconocer texto, imágenes o patrones).

*Diagrama: **Tres formas de dato.** A la izquierda, un dato estructurado: una factura como tabla con columnas fijas (número, cliente, total). Al centro, uno semiestructurado: un pedido en JSON con campos con nombre pero sin columnas fijas. A la derecha, uno no estructurado: el correo de Óscar Vidal, de Tienda Don José, que avisa de un cambio de teléfono. Debajo de cada columna, dónde vive el dato y qué tan difícil es analizarlo: fácil, medio o difícil.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/01-el-dato-como-activo.html#01-diagrama-3))

Una advertencia: «estructurado» no significa «correcto». El campo `region` de la tabla de clientes es estructurado y aun así tiene siete versiones de tres regiones. La estructura dice **dónde** va el dato, no si es verdadero. Y una parte creciente del valor está en lo no estructurado: la queja que un cliente escribe en un correo suele decir más que su ficha. Por eso el curso trata los tres tipos, y por eso el ciclo de vida no puede quedarse solo en las tablas.

## Un activo que no figura en el balance: valor, costo y riesgo de los datos

Un **activo** (*asset*) es algo que la empresa controla y de lo que espera beneficios futuros: una máquina, el inventario, el dinero en caja. Los datos cumplen la definición en sentido práctico: la base de 200.000 clientes sostiene los 100 millones de ingresos, y sin el historial de ventas nadie podría planear la producción. Sin embargo, **casi nunca figuran en el balance** (*balance sheet*), el estado contable que lista lo que la empresa tiene y debe.

La razón es contable y conviene entenderla bien, sin exagerar. Las **NIIF** (*International Financial Reporting Standards*, IFRS, normas internacionales de información financiera), en la norma sobre activos intangibles (la NIC 38, o IAS 38, *International Accounting Standard* 38, en su párrafo 63), dicen en general que las marcas, listas de clientes y partidas parecidas **generadas por la propia empresa** no se reconocen como activo intangible, y se llevan al gasto cuando se incurren (véase [IAS 38](https://www.ifrs.org/issued-standards/list-of-standards/ias-38-intangible-assets/) en el sitio de la fundación IFRS). Dicho con cuidado: esto no significa que los datos no valgan, significa que la contabilidad no sabe medir su valor cuando los construyes tú. Los detalles dependen del país, de cada tipo de dato y de cada norma local, y se confirman con el área de contabilidad. Algunos autores, como Doug Laney en su libro *Infonomics*, proponen tratar la información como un activo y medirla con métodos propios aunque no figure en el balance. Es una idea para pensar, no una regla contable.

Una forma práctica de hablar del dato como activo es con tres preguntas sobre cada conjunto de datos:

- **Valor.** ¿Qué decisiones sostiene? La cifra de clientes activos decide a cuántos clientes se les hace una campaña, cuánto se produce y cuánto se presupuesta.
- **Costo.** ¿Cuánto cuesta capturarlo, guardarlo, protegerlo y limpiarlo? Un dato barato de capturar mal puede ser carísimo de arreglar después (el capítulo [3](https://aaramirez.github.io/ciclo-de-vida-del-dato/03-capturar-y-almacenar.html) lo muestra con la validación del formulario).
- **Riesgo.** ¿Qué pasa si se filtra, se pierde, se altera o se usa para algo que no debía? Los datos de personas son un pasivo tanto como un activo: se clasifican y se protegen (capítulo [13](https://aaramirez.github.io/ciclo-de-vida-del-dato/13-seguridad-y-cumplimiento.html)), y el curso [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/) los trata a fondo.

*Diagrama: **Un activo que no figura en el balance.** A la izquierda, lo que el balance de la empresa sí muestra: caja y cuentas por cobrar, inventario, edificios y maquinaria. A la derecha, lo que casi nunca muestra aunque se usa todos los días: la base de 200.000 clientes, el historial de ventas y las lecturas de la planta. Debajo, tres preguntas que se hacen a cada conjunto de datos: cuál es su valor (qué decisiones sostiene), cuál es su costo (capturar, guardar, limpiar) y cuál es su riesgo (filtración, pérdida, mal uso).* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/01-el-dato-como-activo.html#01-diagrama-4))

Un ejemplo con números supuestos para ver el costo de no cuidar un dato. Imagina que Marcela lanza una campaña por correo a todos sus 231.500 «clientes activos» y que cada envío cuesta US$1 (es un supuesto del ejemplo, no una cifra de la empresa). Como 31.500 de esas cuentas no son clientes que compran hoy, **31.500 dólares** se gastan en duplicados y en cuentas dormidas, además de molestar a clientes que reciben el mensaje dos veces. Y en el próximo reporte la tasa de respuesta saldrá más baja de lo real, porque el denominador está inflado. La mala calidad rara vez es un error visible: es una cifra que se parece lo bastante a la verdad para que nadie dude.

> **En la práctica.** Hoy se habla del dato como activo en las empresas con tres señales concretas. La primera es un **inventario de datos** (cuáles hay, dónde están y de quién son), que empieza en una hoja de cálculo y termina en un **catálogo de datos** (*data catalog*), una herramienta como DataHub, OpenMetadata, Collibra o Microsoft Purview, mencionadas aquí solo como ejemplos públicos del mercado. La segunda es **nombrar un dueño** para cada dato importante. La tercera es medir la **calidad del dato** (*data quality*), es decir, qué tan bien sirve para lo que se usa. Los tres pasos son el hilo del curso: el capítulo [7](https://aaramirez.github.io/ciclo-de-vida-del-dato/07-roles-y-politicas.html) define los roles, el [9](https://aaramirez.github.io/ciclo-de-vida-del-dato/09-calidad-del-dato.html) la calidad y el [16](https://aaramirez.github.io/ciclo-de-vida-del-dato/16-tecnologia-del-gobierno.html) las herramientas.

## El día que dos informes no coinciden: el caso de Gabriela y los clientes activos

Volvamos a Gabriela. Ella no empieza discutiendo quién tiene razón: empieza preguntando **cómo se calculó cada cifra**.

- Finanzas, con datos del ERP, cuenta como **cliente activo** al que tiene **al menos una factura en los últimos 12 meses**. Da 200.000.
- Comercial, con datos del CRM, cuenta como activo a toda cuenta con el **estado «activo»**. Da 231.500.

Son dos definiciones distintas de una misma palabra. Y al abrir el CRM, Gabriela encuentra por qué la segunda cifra es más grande. Los **31.500** de diferencia son dos cosas distintas:

- **18.900 registros duplicados**: el mismo cliente guardado más de una vez (como «Tienda Don José» y «Don José SA»), y por eso contado dos veces.
- **12.600 clientes** que llevan más de un año sin comprar y que siguen marcados «activo», porque nadie cambió el estado.

La cuenta cuadra exactamente: 231.500 − 18.900 − 12.600 = 200.000.

*Diagrama: **Por qué dos informes no coinciden.** Dos barras horizontales. La de arriba es la de Finanzas, desde el ERP: 200.000 clientes con al menos una factura en los últimos 12 meses. La de abajo es la de Comercial, desde el CRM: la misma barra de 200.000 más dos piezas pequeñas al final, que suman 231.500. Una pieza son 12.600 clientes sin comprar hace más de un año y marcados «activo»; la otra son 18.900 registros duplicados. La resta 231.500 − 12.600 − 18.900 da 200.000.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/01-el-dato-como-activo.html#01-diagrama-5))

Hay una enseñanza aquí. Nadie hizo nada mal en el sentido técnico: el CRM guardó lo que los vendedores teclearon, el ERP guardó lo que se facturó. Lo que falta es **gobierno del dato** (*data governance*): acordar quién decide qué significa «cliente activo», quién es responsable de que el dato refleje esa definición y quién arregla los duplicados. Esa palabra se define con cuidado en el capítulo [6](https://aaramirez.github.io/ciclo-de-vida-del-dato/06-dama-dmbok.html); por ahora basta esta versión: el **gobierno del dato** es el conjunto de decisiones, roles y reglas que dicen quién decide qué sobre cada dato. Se distingue de la **gestión de datos** (*data management*), que es el trabajo de ejecutar: cargar, limpiar, guardar. El comité de gobierno que Gabriela montará aprobará en el capítulo [12](https://aaramirez.github.io/ciclo-de-vida-del-dato/12-metadatos-catalogo-linaje.html) una definición única, que será **cliente activo = cliente único, después de unificar duplicados, con al menos una factura en los últimos 12 meses**: 200.000.

El mismo patrón se repite en otros dominios. Sebastián Prieto, el gerente de compras, descubrió que el proveedor «Envases del Litoral» está dado de alta cuatro veces, con los códigos PRV-0142, PRV-0877, PRV-1290 y PRV-1533, uno por cada sede de compras. El maestro de proveedores tiene 1.240 registros y 1.104 proveedores reales: 136 duplicados. Quien suma los pedidos por proveedor ve a «Envases del Litoral» cuatro veces más pequeño de lo que es y pierde fuerza para negociar un descuento por volumen.

## Datos y IA: por qué el ciclo de vida importa más que nunca

Un modelo de IA aprende de datos, y por eso hereda sus problemas, con la diferencia de que los multiplica a escala. El equipo de analítica de Alimentos Ejemplo tiene un modelo de «Riesgo de abandono» que predice qué clientes dejarán de comprar. Si aprende de las 231.500 cuentas «activas» del CRM, cuenta a 12.600 clientes dormidos como si compraran y a 18.900 duplicados como si fueran personas distintas. Aprende un mundo que no existe y lo dice con la seguridad de un cálculo.

La IA agrega tres razones por las que el ciclo de vida del dato importa más que antes:

- **Más datos se usan, con más rapidez.** Antes, un informe lo pedía una persona y lo leía una persona. Ahora un modelo o un asistente consulta los datos de la empresa a toda hora, y un error ya no queda en una diapositiva: se repite en cada respuesta.
- **Los datos no estructurados entran al juego.** Los correos, los PDF y las grabaciones se vuelven material utilizable, y con ellos aparecen datos personales en lugares donde nadie los buscaba.
- **El final del ciclo cuenta más.** Un dato que se debía borrar y quedó en un conjunto de entrenamiento es difícil de sacar. El capítulo [15](https://aaramirez.github.io/ciclo-de-vida-del-dato/15-datos-para-ia.html) estudia el ciclo de vida de los datos para IA, y el curso [IA responsable](https://aaramirez.github.io/ia-responsable/) trata la ética y la regulación.

Ese es el argumento de todo el curso: **un dato no se guarda, se cuida desde que nace hasta que se destruye**. En el capítulo [2](https://aaramirez.github.io/ciclo-de-vida-del-dato/02-etapas-del-ciclo.html) se dibuja ese recorrido en siete etapas.

La idea clave: **Un dato vale lo que valen las decisiones que sostiene, y cuesta lo que cuesta no saber de dónde viene.**

### Pruébate

- **Tienes un papel que dice «48,50». ¿Es un dato o información? ¿Qué le falta para ser lo otro?**
  Respuesta: Es un dato: un hecho suelto. Para ser información le falta contexto: qué mide (un precio), de qué cosa, en qué unidad y cuándo. Ese contexto son los metadatos.
- **¿Por qué se critica la pirámide DIKW, y para qué sirve igual?**
  Respuesta: Se critica porque la frontera entre escalones es borrosa, porque sugiere una sola dirección (en la práctica el conocimiento que ya tienes decide qué datos recoges) y porque la sabiduría no se puede medir ni automatizar. Sirve como brújula para preguntar si algo es un número suelto o sabes qué significa y qué decisión sostiene.
- **Un campo `region` con los valores «Norte», «norte» y «Nrte», ¿es un dato estructurado o no estructurado? ¿Está bien?**
  Respuesta: Es estructurado (cabe en una columna), y no por eso está bien: la estructura dice dónde va el dato, no si es correcto. Tiene tres versiones de una región.
- **¿Por qué las listas de clientes generadas por la propia empresa casi nunca figuran como activo en el balance, y significa eso que no valen?**
  Respuesta: Porque, en general, las normas contables internacionales (IAS 38) no permiten reconocer como activo intangible las listas de clientes generadas internamente. No significa que no valgan: significa que la contabilidad no sabe medir su valor cuando los construyes tú. El detalle lo confirma el área de contabilidad.
- **Finanzas dice 200.000 clientes activos y Comercial dice 231.500. ¿Cuál tiene razón y por qué?**
  Respuesta: Las dos cuentan algo distinto con la misma palabra. Finanzas cuenta clientes con una factura en 12 meses; Comercial, cuentas con estado «activo». La diferencia son 18.900 duplicados y 12.600 clientes sin comprar hace más de un año. El problema no es quién tiene razón sino que nadie acordó una definición.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **codificación de caracteres** (por ejemplo, UTF-8) y por qué un CSV con tildes puede verse con símbolos raros al abrirlo en una hoja de cálculo?
   Pista: busca «UTF-8 qué es CSV tildes».
2. ¿Qué es un **identificador único** y por qué un nombre no sirve como identificador de un cliente?
   Pista: busca «clave primaria identificador único base de datos».
3. ¿Qué es una **API** y por qué un sistema la usa para entregarle datos a otro?
   Pista: busca «qué es una API explicación sencilla».
4. ¿Qué es el **número fiscal** o identificación tributaria en tu país y quién lo asigna?
   Pista: busca el nombre de la autoridad tributaria de tu país.
5. ¿Qué significa que un dato sea **personal** según la ley de protección de datos de tu país?
   Pista: busca el texto de la ley de tu país y la definición de «dato personal».

### Para saber más

- [DAMA International: la asociación de gestión de datos (inglés)](https://dama.org) · referencia
- [IFRS Foundation: IAS 38, activos intangibles (inglés)](https://www.ifrs.org/issued-standards/list-of-standards/ias-38-intangible-assets/) · referencia
- [RFC 8259: el formato JSON (inglés)](https://www.rfc-editor.org/rfc/rfc8259) · referencia
- [RFC 4180: el formato CSV (inglés)](https://www.rfc-editor.org/rfc/rfc4180) · referencia
- [«Sistemas ERP»: de dónde salen las facturas](https://aaramirez.github.io/sistemas-erp/) · curso hermano
- [«Sistemas CRM»: de dónde salen los clientes y sus contactos](https://aaramirez.github.io/sistemas-crm/) · curso hermano
