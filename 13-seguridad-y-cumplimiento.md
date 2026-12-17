---
titulo: "Clasificación, seguridad, privacidad y retención legal"
curso: "Ciclo de vida y gobierno del dato: de la captura a la eliminación"
posicion: "Capítulo 13 de 16"
url: https://aaramirez.github.io/ciclo-de-vida-del-dato/13-seguridad-y-cumplimiento.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Clasificación, seguridad, privacidad y retención legal

*Andrea Salas, de mercadeo, le pide a Gabriela Ferreyra una lista de clientes con correo y teléfono para una campaña, y esa lista ya circula por correo dentro de una hoja de cálculo sin etiqueta. ¿Qué nivel de sensibilidad tiene, quién decide si se entrega y qué piden las leyes de la región? Este capítulo enseña a clasificar los datos en cuatro niveles, a ver qué controles les corresponden, a leer en forma general las leyes de siete países y a distinguir entre quien protege los datos y quien decide sobre ellos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ciclo-de-vida-del-dato/13-seguridad-y-cumplimiento.html.

**Gabriela Ferreyra**, jefa de datos y gobierno del dato de **Alimentos Ejemplo** (empresa ficticia, con datos sintéticos), recibe un martes dos mensajes seguidos. **Andrea Salas**, coordinadora de mercadeo, pide «la lista de clientes con correo y teléfono» para una campaña de fin de año. Y **Ricardo Sandoval**, jefe de tecnología, le cuenta que la hoja `clientes_vip_final_v3.xlsx`, la copia paralela del área comercial, viaja por correo entre vendedores sin ninguna marca que diga qué contiene. Falta una pregunta que se debió hacer cuando el dato nació: **¿qué tan sensible es esto y, por lo tanto, cómo se cuida?** Ese es el tema del capítulo, y su idea central cabe en una frase: la clasificación decide cómo se protege un dato, y la ley decide cuánto se guarda y para qué se puede usar.

Una advertencia para todo el capítulo: lo que dice de leyes es un resumen general, a diciembre de 2026, **y no es asesoría legal**. Las leyes cambian y se interpretan según el caso; los plazos y las cifras son **ilustrativos**. Antes de decidir algo con consecuencias, confirma con el área jurídica. Para el fondo (cifrado, derechos, brechas) hay otro curso, [«Protección de datos»](https://aaramirez.github.io/proteccion-de-datos/), al que este capítulo remite.

Repaso: [en el capítulo 5](https://aaramirez.github.io/ciclo-de-vida-del-dato/05-archivo-retencion-eliminacion.html) se vio cuánto tiempo se guarda cada dato y cómo se borra; aquí se ve **cómo se protege mientras vive** y qué manda la ley.

## Los sobres de la oficina: público, interno, confidencial y secreto

En una oficina de papel hay cuatro clases de sobres. La tarjeta de presentación que se reparte en la feria no lleva sobre: es pública. El memorando para todo el personal va en un sobre común: es interno. El sobre cerrado con el sueldo de cada persona lo abre solo quien debe. Y la fórmula de la receta más vendida está en una caja fuerte, con una lista de las tres personas que tienen llave. Nadie discute el contenido de cada sobre: lo que se decidió, una vez, es **qué sobre le toca a cada papel**.

> **Imagínalo así.** Los sobres de la oficina. Clasificar un dato es decidir en qué sobre va: abierto, común, cerrado o en caja fuerte. El sobre no cambia lo que dice el papel: cambia **quién lo puede abrir, quién lo puede llevar afuera y qué pasa si se pierde**.

La **clasificación de datos** (*data classification*) es exactamente eso: asignar a cada dato un nivel de sensibilidad, del que dependen sus controles. Alimentos Ejemplo usa cuatro niveles:

- **Público**: puede verlo cualquiera, por ejemplo el precio de lista de las arvejas en conserva.
- **Interno**: es del personal, por ejemplo el organigrama o el calendario de entregas. Si se filtra, molesta, pero no daña.
- **Confidencial**: solo lo ve quien lo necesita para su trabajo, por ejemplo el correo y el número fiscal de un cliente, el salario de un empleado o los precios pactados con un proveedor. Si se filtra, hay daño y puede haber multas.
- **Secreto**: una lista corta de personas con nombre, por ejemplo la fórmula de una receta, el plan para comprar otra planta o la llave de cifrado de las copias de seguridad.

**Regla fija del curso: los datos personales son, al menos, Confidenciales.** Un correo de cliente no puede ser Interno por comodidad.

*Diagrama: **Los cuatro sobres de Alimentos Ejemplo.** Cuatro recuadros, de menos a más sensible: Público (precio de lista, lo ve cualquiera), Interno (organigrama, lo ve el personal), Confidencial (correo y número fiscal de un cliente, lo ve quien lo necesita) y Secreto (la fórmula de una receta, una lista corta con nombre). Debajo, la regla: todo dato personal es, al menos, Confidencial.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/13-seguridad-y-cumplimiento.html#13-diagrama-1))

Los nombres y el número de niveles varían: hay empresas con tres y otras con cinco. Lo que importa es que sean **pocos, claros y asociados a controles concretos**; con ocho niveles la gente termina clasificándolo todo igual.

## Esquemas de clasificación: niveles, etiquetas y quién clasifica; datos personales y datos sensibles

Un esquema de clasificación tiene tres piezas. Los **niveles** son los cuatro de arriba. Las **etiquetas** (*labels* o *tags*) son la marca concreta que se pega al dato: una columna del catálogo marcada «Confidencial», un archivo con la etiqueta en sus propiedades, una tabla del almacén con su etiqueta. Y la regla de **quién clasifica**: la decide el **dueño del dato** (*data owner*), con ayuda del ***data steward***, el responsable del significado y la calidad del dato. En Alimentos Ejemplo, Marcela Bustos, dueña del dominio cliente, decide el nivel de los campos de clientes; Diana Cuevas, su *steward*, los etiqueta en el catálogo. Ricardo, que es **custodio** de los sistemas, no clasifica: aplica los controles que el nivel manda (los roles completos están en [el capítulo 7](https://aaramirez.github.io/ciclo-de-vida-del-dato/07-roles-y-politicas.html)).

Dos conceptos de las leyes conviene separar desde ya:

- Un **dato personal** (*personal data*) es el que identifica a una persona o permite identificarla: nombre, correo, teléfono, número fiscal, dirección, también el salario si está ligado a un nombre. Que sea de una persona natural es lo que importa, no que sea «secreto».
- Un **dato sensible** (*sensitive data*) es un dato personal cuyo mal uso puede discriminar o dañar gravemente a la persona. La lista exacta varía por país: suele incluir salud, origen étnico, creencias, orientación sexual, afiliación sindical y datos biométricos. Se trata con más cuidado y, casi siempre, con un consentimiento más explícito. Para el detalle de qué es un dato personal está [el capítulo 1 de «Protección de datos»](https://aaramirez.github.io/proteccion-de-datos/01-que-son-los-datos-personales.html).

El nivel y la «personalidad» del dato son dos preguntas distintas. La fórmula de la receta es Secreto y no es personal; el correo de un cliente es personal y es Confidencial. Un campo puede ser lo uno, lo otro o ambas cosas.

Clasificar cientos de tablas a mano no escala, y la tecnología ayuda en dos frentes. Primero, **guardar la etiqueta**: los catálogos de datos (*data catalog*, el inventario del [capítulo 12](https://aaramirez.github.io/ciclo-de-vida-del-dato/12-metadatos-catalogo-linaje.html)) etiquetan columnas y tablas; Microsoft Purview, por ejemplo, usa **etiquetas de confidencialidad** (*sensitivity labels*) que viajan con los documentos de Office. Segundo, **descubrir lo que no se sabía**: servicios como Sensitive Data Protection de Google Cloud o Amazon Macie recorren bases y archivos buscando patrones (correos, tarjetas, documentos) y proponen la etiqueta. Son productos del mercado, citados como ejemplos: la herramienta **propone** y una persona **decide**.

*Diagrama: **La clasificación y sus controles, de punta a punta.** Cinco pasos en columna: el dato nace en un sistema; el dueño le asigna un nivel y el *steward* lo anota como etiqueta en el catálogo; los controles del nivel se activan, aplicados por el custodio; se revisa cada año y cada vez que cambia el uso; y al final de su vida se elimina de forma segura según el calendario de retención.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/13-seguridad-y-cumplimiento.html#13-diagrama-2))

El proyecto `cvd-ejemplo` trae una clasificación automática de columnas, la de la práctica de este capítulo, con dos pistas: el **nombre de la columna** (si dice «correo» o «teléfono», sospecha) y el **contenido** (si más de la mitad de los valores parecen correos, teléfonos o documentos). Se parece, en pequeño, a las herramientas del mercado, y falla de la misma manera.

## Controles por nivel: acceso por rol y mínimo privilegio, cifrado, enmascaramiento y seudonimización

Un nivel es solo una palabra hasta que se asocia a controles. Los cinco más comunes:

- **Acceso por rol y mínimo privilegio.** El **control de acceso basado en roles** (*role-based access control*, RBAC) da permisos según el puesto («ventas», «nómina»), no persona por persona. El **mínimo privilegio** (*least privilege*) agrega la regla de dar solo lo necesario para el trabajo y nada más.
- **Cifrado** (*encryption*). Volver el dato ilegible para quien no tiene la llave. Se aplica **en tránsito** (cuando viaja por la red) y **en reposo** (cuando está guardado). El funcionamiento de las llaves y los candados está en [el capítulo 3 de «Protección de datos»](https://aaramirez.github.io/proteccion-de-datos/03-que-es-cifrar.html) y el cifrado en discos, copias y nube, en [el capítulo 5](https://aaramirez.github.io/proteccion-de-datos/05-cifrado-en-reposo.html).
- **Enmascaramiento** (*masking*). Mostrar el dato tapado: `555-037-****` en lugar del teléfono completo. Sirve para que un tablero, un ambiente de pruebas o un analista vean la forma del dato sin ver el dato. Los almacenes modernos lo hacen como una regla de columna, por ejemplo con las políticas de enmascaramiento de Snowflake.
- **Seudonimización** (*pseudonymization*). Reemplazar lo que identifica por un código (el cliente «C-48211» en vez de su nombre), y guardar la tabla de equivalencias aparte y mejor protegida. Con la tabla, se vuelve a la persona; sin ella, no. Por eso la ley la sigue tratando como dato personal. Otra técnica distinta, la **anonimización**, busca que ya no se pueda volver a la persona. Cómo se hace bien, y por qué es difícil, está en [el capítulo 13 de «Protección de datos»](https://aaramirez.github.io/proteccion-de-datos/13-anonimizar-de-verdad.html).
- **Registro de accesos** (*audit log*). Guardar quién abrió qué y cuándo. No evita la fuga, pero permite saber si la hubo y a quién avisar.

*Diagrama: **Controles por nivel.** Una matriz de cuatro columnas (Público, Interno, Confidencial, Secreto) y cinco filas: acceso, cifrado, enmascaramiento, compartir fuera y registro. Cada nivel suma controles al anterior: de «cualquiera» a «lista de personas con nombre»; de cifrar al viajar a cifrar también en reposo con llaves aparte; de no enmascarar a enmascarar siempre. Los controles son ilustrativos.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/13-seguridad-y-cumplimiento.html#13-diagrama-3))

Dos advertencias. Primera: **más estricto no siempre es mejor**. Si todo es Secreto, la gente se lleva los datos a una hoja de cálculo para saltarse los controles, el problema del [capítulo 3](https://aaramirez.github.io/ciclo-de-vida-del-dato/03-capturar-y-almacenar.html). Segunda: los controles se eligen **por nivel**, no por sistema. La misma columna de correo debe estar protegida en el ERP (*Enterprise Resource Planning*, el sistema de gestión de la empresa), en la copia de seguridad, en el almacén y en la hoja que alguien se bajó.

> **Laboratorio interactivo: Clasificador de campos**
>
> Arrastra cada campo de Alimentos Ejemplo hasta su nivel (o pulsa el nivel, si prefieres el teclado o el celular) y mira qué controles se activan: acceso, cifrado, enmascaramiento, reglas para compartir y registro. Después de elegir, el laboratorio compara tu nivel con el de la política de ejemplo: por debajo es un riesgo, por encima es un costo, y todo dato personal por debajo de Confidencial se señala aparte. Un contador muestra cuántos campos llevas en cada nivel.
>
> Se usa en la página: https://aaramirez.github.io/ciclo-de-vida-del-dato/13-seguridad-y-cumplimiento.html#13-lab-1

### Práctica (en la terminal): Clasifica las columnas de la tabla de clientes con `cvd-ejemplo`

*Esta sección tiene código; si no programas, mira la salida de ejemplo y sigue.* La práctica corre la clasificación automática sobre `clientes-ejemplo.csv`, la tabla de 200 clientes de cuatro sistemas. El proyecto se descarga una vez, con las instrucciones del [capítulo 1](https://aaramirez.github.io/ciclo-de-vida-del-dato/01-el-dato-como-activo.html). Desde la carpeta `cvd-ejemplo`, corre:

```
# Windows
python -m cvd clasificar clientes-ejemplo.csv

# macOS y Linux
python3 -m cvd clasificar clientes-ejemplo.csv
```

La salida real, que marca como personales las columnas con «sí»:

```
columna         ¿personal?  por el nombre               por el contenido  valores con correo/tel/doc
--------------  ----------  --------------------------  ----------------  --------------------------
id_registro     no          -                           -                 0                         
sistema         no          -                           -                 0                         
nombre          no          -                           -                 0                         
numero_fiscal   sí          identificador               documento         187                       
correo          sí          dato personal de contacto   correo            182                       
telefono        sí          dato personal de contacto   teléfono          192                       
contacto        no          -                           -                 0                         
direccion       sí          dato personal de ubicación  -                 0                         
ciudad          no          -                           -                 0                         
region          no          -                           -                 0                         
segmento        no          -                           -                 0                         
fecha_alta      no          -                           -                 0                         
ultima_compra   no          -                           -                 0                         
estado          no          -                           -                 0                         
limite_credito  no          -                           -                 0                         
actualizado     no          -                           -                 0                         
notas           no          -                           -                 4                         

Columnas detectadas como datos personales: 4 de 17
Ojo: estas columnas NO se marcaron, pero algunos valores parecen datos personales: notas
Y ninguna regla de forma detecta un nombre de persona escrito en texto libre: revisa a mano.
```

1. Anota las cuatro columnas que marcó y el nivel que les asignarías (todas, al menos Confidencial).
2. Mira la columna `contacto`: tiene nombres de personas («Ana Gómez») y el programa la dejó en «no». Anota qué nivel le corresponde.
3. Mira `notas`: 4 valores tienen un teléfono, un correo o una cédula escritos a mano. Anota qué harías con esa columna.

**Qué observar:** que el programa marca 4 de 17 columnas y se le escapan `contacto` (nombres de personas) y `notas` (valores sueltos con teléfono, correo o cédula). La clasificación automática es un **primer borrador**: ve lo que tiene forma de dato personal y no entiende nada de lo que hay dentro de un texto libre. Por eso la última palabra la tiene el dueño del dato.

## Las leyes de datos personales de la región, en forma general

Casi todos los países de América Latina tienen una ley de protección de datos personales, y una empresa con clientes en varios queda sujeta a varias a la vez. Esta sección las resume **a diciembre de 2026**; el fondo está en [el capítulo 11 de «Protección de datos»](https://aaramirez.github.io/proteccion-de-datos/11-leyes-en-el-mundo-y-la-region.html).

| País | Ley principal | Autoridad | A diciembre de 2026 |
|---|---|---|---|
| Brasil | LGPD (*Lei Geral de Proteção de Dados*), Lei 13.709 de 2018 | ANPD (*Autoridade Nacional de Proteção de Dados*) | Vigente |
| Argentina | Ley 25.326 de 2000 | Agencia de Acceso a la Información Pública (AAIP, *Access to Public Information Agency*) | Vigente |
| Colombia | Ley 1581 de 2012, con decretos reglamentarios | Superintendencia de Industria y Comercio | Vigente |
| México | Nueva Ley Federal de Protección de Datos Personales en Posesión de los Particulares, publicada el 20 de marzo de 2025 | Secretaría Anticorrupción y Buen Gobierno (el INAI, *Instituto Nacional de Transparencia, Acceso a la Información y Protección de Datos Personales*, que era la autoridad, desapareció) | Vigente; reemplazó a la de 2010 |
| Perú | Ley 29733 de 2011, con un reglamento nuevo (Decreto Supremo 016-2024-JUS) | Autoridad Nacional de Protección de Datos Personales | Reglamento vigente desde fines de marzo de 2025 (fecha exacta: consultar) |
| Uruguay | Ley 18.331 de 2008 | Unidad Reguladora y de Control de Datos Personales, dentro de la AGESIC (*Agencia de Gobierno Electrónico y Sociedad de la Información y del Conocimiento*) | Vigente |
| Chile | Ley 21.719 de 2024 | Agencia de Protección de Datos Personales | Aplazada: la Ley 21.855 la hace regir desde el 15 de octubre de 2027 |

Tres notas que importan. Primera, **México** cambió de ley y de autoridad en 2025: quien tenga un resumen más viejo, con el INAI, tiene un resumen desfasado. Segunda, **Perú** conservó su ley y renovó su reglamento, que agrega el aviso de ciertos incidentes a la autoridad. Tercera, **Chile** había previsto que su ley rigiera el 1 de diciembre de 2026, pero una ley publicada el 23 de noviembre de 2026 movió la fecha al 15 de octubre de 2027; hasta entonces sigue la ley antigua. El texto oficial de la fecha chilena no se pudo verificar al redactar: la confirman fuentes jurídicas y el curso [«Protección de datos»](https://aaramirez.github.io/proteccion-de-datos/11-leyes-en-el-mundo-y-la-region.html), y debe verificarse en el Diario Oficial.

> **Laboratorio interactivo: Mapa de leyes**
>
> Elige un país (o cambia a «Por tema» y elige, por ejemplo, el aviso de incidentes) y mira la ley, la autoridad, la base legal, los derechos, el aviso de incidentes y el estado a diciembre de 2026. Cada dato lleva un sello: texto oficial, fuente secundaria o consultar. Donde no se pudo comprobar, el laboratorio dice «consultar» en lugar de inventar. Todo es un resumen general y debe confirmarse con un abogado.
>
> Se usa en la página: https://aaramirez.github.io/ciclo-de-vida-del-dato/13-seguridad-y-cumplimiento.html#13-lab-2

## Qué piden casi todas: finalidad, consentimiento o base legal, derechos de las personas, seguridad y notificación de incidentes

Las leyes difieren en los detalles, pero comparten un esqueleto muy parecido al del **RGPD** (*Reglamento General de Protección de Datos*, el europeo). Cinco ideas aparecen en casi todas:

1. **Finalidad.** Los datos se recogen para algo concreto, y ese algo se le dice a la persona. Usarlos para otra cosa necesita revisar el permiso. Es el principio detrás del **uso secundario** del [capítulo 4](https://aaramirez.github.io/ciclo-de-vida-del-dato/04-usar-y-transformar.html): el correo que un cliente dio para recibir su factura no es, sin más, un permiso para una campaña.
2. **Consentimiento o base legal.** Para tratar un dato personal hace falta el **consentimiento** (*consent*) de la persona o, según la ley, otra **base legal** (*legal basis*): una obligación legal, la ejecución de un contrato, el interés legítimo. Brasil enumera diez bases (art. 7 de la LGPD); la ley colombiana exige la autorización previa, expresa e informada, salvo mandato legal o judicial.
3. **Derechos de las personas.** Acceder a sus datos, corregirlos, pedir que se supriman y oponerse. En México son los derechos **ARCO** (acceso, rectificación, cancelación y oposición); en Brasil, el artículo 18 de la LGPD enumera más, entre ellos la portabilidad. [El capítulo 10 de «Protección de datos»](https://aaramirez.github.io/proteccion-de-datos/10-tus-derechos.html) los explica.
4. **Seguridad.** Medidas técnicas y de organización proporcionales al riesgo. Las leyes casi nunca dicen «cifra esto»: piden medidas adecuadas, y los niveles de clasificación son la manera de demostrar que se pensó.
5. **Notificación de incidentes.** Si hay una fuga que puede dañar a las personas, hay que avisar a la autoridad, a las personas o a ambas. Aquí las leyes difieren más. Brasil manda avisar a la autoridad y a la persona cuando hay riesgo o daño relevante, y deja el plazo a la autoridad. Colombia pide informar a la autoridad de las violaciones de los códigos de seguridad. México manda informar de inmediato a la persona cuando la vulneración afecta significativamente sus derechos. Perú y Uruguay avisan a la autoridad; la ley argentina, en el texto consultado, no trae esa obligación. Cómo se responde a una brecha está en [el capítulo 14 de «Protección de datos»](https://aaramirez.github.io/proteccion-de-datos/14-brechas-de-datos.html).

*Diagrama: **Cinco cosas que piden casi todas las leyes.** Cinco filas, cada una con un concepto a la izquierda y un ejemplo de Alimentos Ejemplo a la derecha: finalidad (los correos de facturación no sirven para una campaña sin revisar el permiso), consentimiento o base legal (casilla en el formulario web, con su fecha), derechos de las personas (un pedido se responde y queda registro), seguridad (los controles del nivel) y aviso de incidentes (un plan con responsables). Al pie: las leyes difieren en plazos, formas y sanciones.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/13-seguridad-y-cumplimiento.html#13-diagrama-4))

Con estas cinco ideas se responde a Andrea. Gabriela mira **para qué** se capturaron esos correos (facturación), **qué permiso** dieron los clientes y **qué dice la ley** de cada país. Si el permiso no cubre una campaña, la campaña espera, o se hace solo con quienes sí aceptaron.

## Retención legal y tributaria: los plazos de conservación varían por país y se consultan con el área jurídica

La ley también **obliga a guardar**. Las facturas, los contratos, la nómina y los libros contables tienen plazos de conservación que fijan las leyes tributarias, comerciales y laborales, y **varían por país**. Los plazos del ejemplo son **ilustrativos**; los reales se consultan con el área jurídica y tributaria. El calendario, la retención por litigio y el borrado en cascada se vieron en [el capítulo 5](https://aaramirez.github.io/ciclo-de-vida-del-dato/05-archivo-retencion-eliminacion.html).

Lo que este capítulo agrega es **el choque de dos reglas**. Del lado de la privacidad, una persona puede pedir que se supriman sus datos. Del lado tributario, la empresa debe conservar la factura. ¿Cuál gana? En general, **la obligación legal de conservar prevalece** sobre el pedido de supresión, pero solo para lo que la ley obliga a guardar, y por el plazo que la ley manda. Lo demás se borra. El comando del capítulo 5 (`python -m cvd retencion --calendario retencion-ejemplo.csv --hoy 2026-12-16`) muestra el caso. Una fila de su salida real:

```
id    tipo     fecha       decisión   motivo
----  -------  ----------  ---------  ----------------------------------------------
D028  factura  2023-05-10  bloquear   supresión pedida, pero la ley obliga a guardarlo hasta 2033-05-10: se bloquea su uso
```

La factura de 2023, de un cliente que pidió su supresión, **no se borra, pero se bloquea**: solo sirve al fin legal y se destruye al vencer el plazo. Los diez años son del calendario ilustrativo, no un plazo de ley.

La clasificación ayuda aquí también. Un dato Confidencial que se debe conservar diez años se conserva **cifrado, con acceso restringido y con registro**, no en una carpeta compartida «por si acaso».

## Del cumplimiento al gobierno: registro de tratamientos, evaluaciones de impacto y auditoría

Cumplir no es un trámite de una vez: es un ciclo. Tres herramientas, que varias leyes y prácticas de buen gobierno piden en alguna forma (se confirma por país), lo arman:

- **Registro de tratamientos** (*record of processing activities*, a veces *ROPA*): una lista de qué datos personales usa la empresa, para qué, con qué base legal, dónde están, quién los ve y cuánto tiempo se guardan. Es, en lenguaje de este curso, **el catálogo y el calendario de retención, vistos desde la ley**. Si el catálogo está bien hecho, el registro sale casi solo.
- **Evaluación de impacto** (*data protection impact assessment*, DPIA): antes de un uso nuevo y riesgoso (un programa de fidelización con perfiles de compra, o entrenar un modelo con datos de clientes), se pregunta qué podría salir mal para las personas y cómo se reduce el riesgo.
- **Auditoría** (*audit*): alguien independiente comprueba que lo escrito se cumple y deja evidencia.

*Diagrama: **El ciclo anual del cumplimiento.** Cuatro recuadros unidos en círculo: registro de tratamientos, evaluación de impacto, políticas y controles, y auditoría; de la auditoría se vuelve al registro, ya actualizado. En el centro, el comité de gobierno del dato, que revisa el ciclo cada año.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/13-seguridad-y-cumplimiento.html#13-diagrama-5))

La conexión con el gobierno es directa. El **comité de gobierno del dato** (Valeria Saavedra de presidenta, los cinco dueños de dominio, Ricardo y Gabriela, una vez al mes) aprueba las políticas, revisa el registro y recibe los hallazgos de la auditoría. Sin él, cada área cumple por su cuenta y quedan huecos.

## Seguridad y gobierno no son lo mismo: quién protege y quién decide

Es común delegar todo en tecnología: «eso es de seguridad informática». Pero hacen preguntas distintas:

- La **seguridad** responde **cómo se protege**: ¿quién puede entrar?, ¿está cifrado?, ¿hay copia y se probó? Es trabajo del área de tecnología y del custodio, Ricardo.
- El **gobierno del dato** responde **qué se protege y por qué**: ¿qué nivel tiene este campo?, ¿para qué se puede usar?, ¿cuánto tiempo se guarda? Es trabajo de los dueños de dominio, el comité y la oficina de Gabriela.

La clasificación es el punto donde se tocan. **La decide el gobierno y la aplica la seguridad.** Si falta el gobierno, seguridad protege «todo igual» o adivina; si falta la seguridad, el gobierno escribe políticas que nadie puede hacer cumplir. Ejemplo típico: un sistema bien protegido que entrega datos de clientes a una campaña que nunca debió existir. Faltó la decisión de gobierno.

*Diagrama: **Quién protege y quién decide.** Dos columnas. Seguridad, a cargo del custodio (Ricardo): quién puede entrar, si está cifrado, si hay copia. Gobierno, a cargo de los dueños y del comité: qué nivel tiene, para qué se usa, cuánto se guarda. Abajo, en el centro, la clasificación: la decide el gobierno y la aplica la seguridad.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/13-seguridad-y-cumplimiento.html#13-diagrama-6))

> **En la práctica.** En una empresa de alimentos de la región, la jefa de datos descubrió que el tablero comercial mostraba el teléfono completo de cada cliente a todos los vendedores. Tecnología había hecho todo bien (acceso por usuario, cifrado), pero nadie había decidido que el teléfono era Confidencial. El arreglo no fue técnico: el dueño del dominio cliente fijó el nivel, el *steward* lo anotó en el catálogo y el tablero empezó a mostrar el teléfono enmascarado a quien no lo necesitaba. Seguridad aplicó la regla que gobierno escribió. (Ejemplo genérico.)

Más adelante, [el capítulo 16](https://aaramirez.github.io/ciclo-de-vida-del-dato/16-tecnologia-del-gobierno.html) enseña las familias de herramientas que ayudan a etiquetar, y [el capítulo 15](https://aaramirez.github.io/ciclo-de-vida-del-dato/15-datos-para-ia.html), qué pasa cuando esos mismos datos alimentan un modelo de inteligencia artificial.

### Práctica (en el navegador): Lee el artículo de seguridad y el de incidentes de la ley de tu país

Elige **una** ley de las siete, la de tu país o la de un país donde tu empresa tenga clientes, y abre su texto oficial: [Brasil, LGPD](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm) · [Argentina, Ley 25.326](https://www.argentina.gob.ar/normativa/nacional/ley-25326-64790/texto) · [Colombia, Ley 1581](https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=49981) · [México, la ley federal](https://www.diputados.gob.mx/LeyesBiblio/pdf/LFPDPPP.pdf) · [Perú, nota del Ministerio de Justicia sobre el reglamento](https://www.gob.pe/institucion/minjus/noticias/1067368-ejecutivo-aprueba-nuevo-reglamento-de-la-ley-de-proteccion-de-datos-personales) · [Uruguay, Ley 18.331](https://www.impo.com.uy/bases/leyes/18331-2008).

1. Con `Ctrl+F`, busca «seguridad» o «segurança» y copia el artículo sobre medidas de seguridad.
2. Busca «incidente», «vulneración» o «violaciones»: ¿a quién se avisa?, ¿hay plazo en la ley o lo fija otra norma?
3. Compara con el laboratorio «Mapa de leyes» y escribe la pregunta que le harías a un abogado.

**Qué observar:** si la ley dice cómo proteger (casi nunca: pide medidas «adecuadas») y si fija el plazo del aviso o lo deja a otra norma. Observa también si tu lectura coincide con el resumen de este capítulo: si no, manda la ley vigente, no el resumen, y la consulta es con el área jurídica.

La idea clave: **Cada dato tiene un nivel de sensibilidad y un plazo de vida: la clasificación decide cómo se protege y la ley decide cuánto se guarda.**

### Pruébate

- **¿Por qué un correo de cliente no puede clasificarse como Interno?**
  Respuesta: Porque es un dato personal, y la regla del curso es que los datos personales son, al menos, Confidenciales. Clasificarlo como Interno por comodidad lo dejaría con menos controles de los que corresponden.
- **¿Quién decide el nivel de un dato, quién lo anota y quién aplica los controles?**
  Respuesta: Lo decide el dueño del dato; lo anota el *steward* como etiqueta en el catálogo; lo aplica el custodio de los sistemas. Es la diferencia entre gobierno (decide) y seguridad (protege).
- **¿Qué falló en la clasificación automática de `cvd-ejemplo`?**
  Respuesta: Marcó 4 de 17 columnas y se le escaparon `contacto` (nombres de personas) y `notas` (4 valores con teléfono, correo o cédula). La automática ve formas de dato, no el sentido de un texto libre, y por eso se revisa a mano.
- **¿Qué cinco cosas piden casi todas las leyes de datos personales de la región?**
  Respuesta: Finalidad, consentimiento o base legal, derechos, seguridad y notificación de incidentes.
- **Un cliente pide que se borre su factura de hace tres años y la ley manda conservarla. ¿Qué se hace?**
  Respuesta: Se bloquea su uso, para que solo sirva a la obligación legal, y se destruye cuando vence el plazo que manda la ley. Lo demás de ese cliente que no esté obligado a guardarse sí se borra. El plazo concreto se consulta con el área jurídica.
- **¿Qué cambió en Chile en noviembre de 2026?**
  Respuesta: Una ley publicada el 23 de noviembre de 2026 aplazó la entrada en vigor de la Ley 21.719 al 15 de octubre de 2027; hasta entonces rige la ley antigua. Conviene confirmarlo en el Diario Oficial.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué distingue al **responsable** del **encargado del tratamiento** en las leyes de datos personales, y quién responde si el encargado falla?
   Pista: busca «responsable y encargado del tratamiento RGPD».
2. ¿Qué es una **evaluación de impacto en protección de datos** (DPIA) y en qué casos la exige el RGPD europeo?
   Pista: busca «DPIA artículo 35 RGPD».
3. ¿Qué diferencia hay entre el enmascaramiento **estático** y el **dinámico** de datos?
   Pista: busca «static vs dynamic data masking».
4. ¿Qué es el **interés legítimo** como base legal y por qué se discute tanto?
   Pista: busca «interés legítimo base legal ponderación».
5. ¿Qué dice la guía **NIST SP 800-88** (*Special Publication*, publicación especial del instituto de normas de EE. UU.) sobre destruir de verdad un dato y por qué importa para la retención?
   Pista: busca «NIST SP 800-88 media sanitization».

### Para saber más

- [«Protección de datos»: las leyes en el mundo y en la región](https://aaramirez.github.io/proteccion-de-datos/11-leyes-en-el-mundo-y-la-region.html) · curso hermano
- [«Protección de datos»: brechas de datos y respuesta](https://aaramirez.github.io/proteccion-de-datos/14-brechas-de-datos.html) · curso hermano
- [Microsoft Purview: etiquetas de confidencialidad (inglés)](https://learn.microsoft.com/en-us/purview/sensitivity-labels) · ejemplo de producto
- [Google Cloud: Sensitive Data Protection (inglés)](https://cloud.google.com/sensitive-data-protection/docs/sensitive-data-protection-overview) · ejemplo de producto
- [Amazon Macie: qué es (inglés)](https://docs.aws.amazon.com/macie/latest/user/what-is-macie.html) · ejemplo de producto
- [NIST SP 800-88 Rev. 2: guía de sanitización de medios (inglés)](https://csrc.nist.gov/pubs/sp/800/88/r2/final) · referencia
- [ANPD de Brasil: incidentes de seguridad (portugués)](https://www.gov.br/anpd/pt-br/assuntos/incidente-de-seguranca) · autoridad
- [AAIP de Argentina: datos personales](https://www.argentina.gob.ar/aaip/datospersonales) · autoridad
