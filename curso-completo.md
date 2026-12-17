# Ciclo de vida y gobierno del dato: de la captura a la eliminación

> Qué es un dato y por qué es un activo, las etapas de su ciclo de vida (captura, almacenamiento, uso, transformación, archivo, retención y eliminación segura), los modelos de ciclo de vida que existen, el gobierno del dato con DAMA-DMBOK, sus roles, políticas y modelos de madurez, la calidad del dato, los datos maestros, los metadatos, el catálogo y el linaje, la seguridad, la privacidad y el cumplimiento, el efecto de las arquitecturas modernas y de la inteligencia artificial sobre el ciclo, y las herramientas del mercado.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/ciclo-de-vida-del-dato/

---

# Tabla de contenido

*Los 16 capítulos con sus secciones, sus laboratorios y sus prácticas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ciclo-de-vida-del-dato/temario.html.

## Parte 1 · El dato y su recorrido

Qué es un dato, por qué vale dinero y cuáles son las etapas de su vida, de la captura a la eliminación.

### 01. Qué es un dato y por qué es un activo de la empresa

La diferencia entre dato, información y conocimiento, los sistemas donde nacen los datos y por qué descuidarlos cuesta dinero, riesgo y confianza.

- La despensa y el recibo: un dato suelto no sirve, un dato con contexto sí
- Dato, información y conocimiento: la pirámide DIKW (*Data, Information, Knowledge, Wisdom*, dato, información, conocimiento, sabiduría) y sus críticas
- Dónde nacen los datos: ERP (*Enterprise Resource Planning*, planificación de recursos empresariales), CRM (*Customer Relationship Management*, gestión de la relación con clientes), punto de venta, sensores y formularios
- Estructurados, semiestructurados y no estructurados: una factura, un JSON y un correo
- Un activo que no figura en el balance: valor, costo y riesgo de los datos
- El día que dos informes no coinciden: el caso de Gabriela y los clientes activos de Alimentos Ejemplo
- Datos y IA: por qué el ciclo de vida importa más que nunca

**Laboratorios**

- El mismo dato, cuatro sistemas: haz clic en un cliente de Alimentos Ejemplo y mira cómo lo guardan el ERP, el CRM, el punto de venta y el formulario web, con sus diferencias
- ¿Dato, información o conocimiento?: clasifica doce enunciados de la empresa y mira qué le falta a cada uno para subir un escalón

**Prácticas**

- Descarga `clientes-ejemplo.csv` y ábrelo en tu hoja de cálculo o con `python -m cvd perfil clientes-ejemplo.csv`. Qué observar: cuántas filas hay, qué columnas están vacías y qué significa una fila según el sistema de donde vino

**La idea clave:** Un dato vale lo que valen las decisiones que sostiene, y cuesta lo que cuesta no saber de dónde viene.

### 02. Las etapas del ciclo de vida y los modelos que existen

El recorrido completo de un dato en siete etapas y una comparación honesta de los modelos de ciclo de vida que publican DAMA y otras fuentes.

- La vida de una factura: de la creación a la trituradora, en siete etapas
- Creación o captura, almacenamiento, uso y compartición, transformación, archivo, retención y eliminación
- El ciclo no es una línea: bucles, atajos y datos que nunca llegan al final
- El ciclo en DAMA-DMBOK: planificar, diseñar y habilitar, crear u obtener, mantener, usar, mejorar y retirar
- Otros modelos: el ciclo de curación del DCC (*Digital Curation Centre*), DataONE, el ciclo de datos científicos del USGS y la gestión del ciclo de vida de la información (ILM, *Information Lifecycle Management*)
- Qué comparten todos y qué cambia según quien los dibuja: gobierno, curación o almacenamiento
- Quién es responsable en cada etapa: una matriz de etapas y áreas de Alimentos Ejemplo

**Laboratorios**

- El viaje de un pedido: arrastra un dato por las siete etapas y mira qué sistema, qué área y qué riesgo corresponde a cada una
- Cuatro modelos, un mismo dato: elige un modelo (DAMA, DCC, DataONE, USGS) y mira cómo reparte las mismas etapas y cuáles no tiene

**Prácticas**

- Compara en sus páginas públicas los ciclos del DCC, el USGS y DataONE. Qué observar: qué etapas comparten, cuál trae la eliminación y cuál no

**La idea clave:** Todos los modelos de ciclo de vida describen lo mismo con distinto énfasis: el dato nace, se usa, se cambia y debe poder morir.

### 03. Creación y almacenamiento: lo que se decide cuando el dato nace

Por qué la mayoría de los problemas de datos se originan en la captura, y cómo las decisiones de formato, dónde se guarda y cómo se respalda marcan el resto de la vida.

- El formulario mal diseñado: cada campo libre es un problema futuro
- Capturar bien: validación en el origen, listas cerradas, formatos estándar y datos mínimos
- Fuentes automáticas: sensores, registros (*logs*) y puntos de venta
- Dónde se guarda: bases operativas, hojas de cálculo, archivos y la nube (a fondo en «Bases de datos»)
- Copias de seguridad, replicación y recuperación ante desastres: RPO (*Recovery Point Objective*, objetivo de punto de recuperación) y RTO (*Recovery Time Objective*, objetivo de tiempo de recuperación)
- La hoja de cálculo paralela: el almacén que nadie gobierna
- Cuando la IA captura: transcripciones, lectura de documentos y formularios por voz

**Laboratorios**

- Formulario con y sin reglas: llena el mismo formulario de alta de cliente con validación activada y desactivada y mira cuántos registros sucios entran en 100 altas
- RPO y RTO: mueve la frecuencia de la copia de seguridad y mira cuántas horas de ventas se perderían y cuánto tarda en volver el servicio

**Prácticas**

- Corre `python -m cvd captura --sin-validar` y luego `--validar` sobre las 100 altas de ejemplo. Qué observar: qué campos concentran los errores y cuáles se habrían evitado en el origen
- Lee cómo definen RPO y RTO el glosario del NIST y la guía pública de recuperación ante desastres de AWS. Qué observar: por qué los dos son objetivos y no mediciones

**La idea clave:** Corregir un dato en el origen cuesta centavos; corregirlo cuando ya está en cinco sistemas cuesta una auditoría.

### 04. Uso, compartición y transformación: cuando el dato se mueve y cambia

Cómo se comparten y se transforman los datos sin perder su significado, y por qué cada copia y cada transformación es un riesgo y una oportunidad.

- La receta que se copia de mano en mano: qué le pasa al dato cuando cambia de dueño
- Compartir: dentro del área, entre áreas, con terceros y con reguladores
- Acuerdos de uso, contratos de datos (*data contracts*) y licencias
- Transformar: limpiar, enriquecer, agregar, anonimizar y derivar (el recorrido técnico está en «Ingeniería de datos»)
- El problema de las copias: extracciones a hojas de cálculo, informes por correo y versiones que se contradicen
- Usos secundarios: el dato que se usa para algo distinto de aquello para lo que se capturó
- Autoservicio de datos y IA: más gente usa más datos, con más preguntas de gobierno

**Laboratorios**

- Teléfono descompuesto: haz que un dato pase por cinco transformaciones y mira en qué paso cambia su significado y cuánto se desvía la cifra final
- ¿Se puede compartir?: elige un dato, un destino (otra área, un proveedor, un regulador) y un propósito, y mira qué condiciones exige

**Prácticas**

- Lee el estándar abierto de contratos de datos ODCS. Qué observar: qué partes del contrato de «clientes activos» aparecen en él
- Corre `python -m cvd perfil clientes-ejemplo.csv` y mira la columna región. Qué observar: qué transformación pendiente explica sus siete valores

**La idea clave:** Cada transformación y cada copia deben dejar rastro: un dato que viaja sin su historia pierde su significado.

### 05. Archivo, retención y eliminación segura: el final del ciclo

Cuánto tiempo se guarda cada dato, cuándo pasa a un archivo, cómo se destruye sin dejar rastro y por qué el final del ciclo es la etapa que más se olvida.

- El trastero de la casa: guardar todo es caro y peligroso, no guardar nada es ilegal
- Archivo: datos que ya no se usan a diario pero se deben poder encontrar
- Retención: calendario de conservación, plazos legales, plazos de negocio y retención por litigio (*legal hold*)
- Eliminación, anonimización y destrucción segura: borrar un archivo no es destruir el dato; criterios de sanitización de medios como los de la guía NIST SP 800-88
- Borrar en cascada: copias de seguridad, réplicas, informes y hojas de cálculo con el mismo dato
- Derecho de supresión y retención: qué hacer cuando un cliente pide borrar lo que la ley manda guardar
- Cómo se prueba que se borró: evidencia y certificados

**Laboratorios**

- Calendario de retención: asigna un plazo a doce tipos de datos de Alimentos Ejemplo (facturas, currículos, grabaciones, lecturas de sensores) y mira cuántos terabytes y cuánto riesgo se acumulan en diez años
- ¿Dónde sigue estando?: pide borrar a un cliente y sigue su dato por el ERP, el CRM, las copias, el almacén y los informes hasta ver dónde queda

**Prácticas**

- Corre `python -m cvd retencion --calendario retencion-ejemplo.csv --hoy 2026-12-16`. Qué observar: qué registros vencieron, cuáles no se pueden borrar todavía y por qué

**La idea clave:** Un dato que se conserva más de lo debido es un pasivo; un dato que se borra antes de lo debido es una infracción: el calendario de retención decide los dos.

## Parte 2 · Gobierno del dato

Quién decide sobre los datos, con qué reglas y cómo se sabe si la empresa lo hace bien.

### 06. Gobierno del dato y DAMA-DMBOK: las áreas de conocimiento

Qué es el gobierno del dato, en qué se distingue de la gestión del dato y cómo ordena DAMA-DMBOK los temas con su rueda de once áreas de conocimiento.

- El código de tránsito de los datos: sin reglas todos manejan, pero nadie llega
- Gobierno y gestión: quién decide y quién ejecuta
- DAMA International y el DMBOK (*Data Management Body of Knowledge*, cuerpo de conocimiento de la gestión de datos): qué es y qué no es
- La rueda de DAMA: gobierno al centro y las áreas de arquitectura, modelado, almacenamiento, seguridad, integración, documentos y contenido, datos maestros y de referencia, almacenes e inteligencia de negocio, metadatos y calidad
- Otras visiones: ISO/IEC 38505-1 sobre gobierno de los datos y el marco de DCAM (*Data Management Capability Assessment Model*) del EDM Council
- Los beneficios de gobernar y el costo de no hacerlo: argumentos para el comité de dirección
- Por dónde empezar: gobernar un dominio y no toda la empresa

**Laboratorios**

- La rueda de DAMA: haz clic en cada área y mira qué pregunta responde, qué problema de Alimentos Ejemplo resuelve y con qué otras áreas se toca
- Gobierno o gestión: clasifica quince tareas (aprobar una política, cargar un archivo, definir un plazo, corregir un duplicado) y mira de qué lado cae cada una

**Prácticas**

- Abre el sitio público de DAMA International y la página del DMBOK. Qué observar: cuáles son las áreas de conocimiento y cuál de ellas se parece más a un problema de tu área
- Compara la ficha pública de ISO/IEC 38505-1 con la descripción del modelo DCAM. Qué observar: qué tiene cada uno que la rueda de DAMA no tiene

**La idea clave:** El gobierno del dato no es un proyecto de tecnología: es acordar quién decide qué sobre cada dato.

### 07. Roles, políticas y estándares: dueño, custodio, steward y comité

Quién responde por cada dato, cómo se organiza un comité de gobierno y cómo se escriben políticas y estándares que la gente cumpla.

- El edificio de apartamentos: propietario, administrador y portero
- Dueño del dato (*data owner*), custodio (*data custodian*) y *data steward* (responsable de la calidad y el significado del dato): quién hace qué
- Dominios de datos: cliente, producto, proveedor, empleado y finanzas, con su dueño en Alimentos Ejemplo
- El comité de gobierno y la oficina de gobierno del dato: quién se sienta, cada cuánto y qué decide
- El director de datos (CDO, *Chief Data Officer*) y la jefa de datos: dónde cuelga el gobierno en el organigrama
- Política, estándar, procedimiento y guía: cuatro niveles de documento con ejemplos
- Matriz RACI (*Responsible, Accountable, Consulted, Informed*, responsable, quien rinde cuentas, consultado, informado) de las decisiones de datos
- Que se cumpla: incentivos, excepciones y auditoría

**Laboratorios**

- Asigna los roles: arrastra a Valeria, Sebastián, Tomás, Marcela, Ricardo y Gabriela a los papeles de dueño, custodio y steward de cada dominio y mira qué conflictos aparecen
- Redactor de políticas: elige un tema (acceso, calidad, retención), completa los campos de la plantilla y mira si el documento es política, estándar o procedimiento

**Prácticas**

- Busca el ejemplo público de política de gobierno de datos de una universidad o de un gobierno de tu país. Qué observar: qué roles define, qué decisiones reserva al comité y cuál no se podría cumplir sin una herramienta

**La idea clave:** Un dato sin dueño nombrado es un dato de nadie: el rol se escribe con nombre, no con cargo genérico.

### 08. Modelos de madurez y cómo se arranca un programa de gobierno

Cómo se mide en qué punto está una empresa, qué modelos de madurez existen y cómo se arma un programa de gobierno que dé resultados antes de un año.

- La escalera: de apagar incendios a gestionar datos como un activo
- Los modelos de madurez: el DMM del CMMI Institute (*Data Management Maturity*), DCAM del EDM Council y la evaluación de DAMA
- Las dimensiones que se evalúan: estrategia, gobierno, calidad, arquitectura, plataforma y procesos
- Autoevaluación de Alimentos Ejemplo: dónde está cada dominio hoy
- Del diagnóstico a la hoja de ruta: victorias tempranas y apuestas largas
- Cómo se mide el programa: indicadores de gobierno, adopción y valor
- Los fracasos típicos: gobierno burocrático, sin patrocinio, sin herramientas o sin incentivos

**Laboratorios**

- Autoevaluación: responde doce preguntas sobre un dominio de datos y mira tu nivel de madurez y el radar por dimensión
- Hoja de ruta: arrastra iniciativas a los trimestres y mira el beneficio y el esfuerzo acumulado; el laboratorio avisa si empiezas por una apuesta larga sin patrocinio

**Prácticas**

- Mira cómo describen hoy DCAM el EDM y el CMMI su propio sitio. Qué observar: qué modelos siguen vigentes y cuáles ya no se publican

**La idea clave:** Se gobierna primero lo que duele y se mide lo que se logra: la madurez es un camino, no un título.

## Parte 3 · Calidad, datos maestros y metadatos

Cómo se sabe que un dato es bueno, cómo se unifica el cliente o el producto y cómo se documenta de dónde viene cada número.

### 09. Calidad del dato: dimensiones y reglas

Las seis dimensiones de la calidad con ejemplos cotidianos, cómo se escriben las reglas que las verifican y qué dicen los estándares.

- La receta con ingredientes vencidos: un buen cocinero no arregla un mal insumo
- Exactitud, completitud, oportunidad, consistencia, unicidad y validez: seis preguntas distintas
- Otras dimensiones y los estándares: ISO 8000 y el modelo de calidad de ISO/IEC 25012
- De la dimensión a la regla: formato, rango, obligatoriedad, referencia y reglas entre campos
- Calidad para qué: «apto para el uso» (*fit for purpose*) y por qué el mismo dato puede ser bueno para una cosa y malo para otra
- Perfilado de datos (*data profiling*): conocer los datos antes de decidir las reglas
- Reglas con IA: sugerir reglas, detectar anomalías y limpiar con modelos, con sus riesgos

**Laboratorios**

- Seis dimensiones, una tabla: mira una tabla de clientes con errores sembrados y marca qué dimensión viola cada uno
- Constructor de reglas: escribe reglas de formato, rango y obligatoriedad sobre la tabla y mira cuántos registros pasan y cuáles fallan

**Prácticas**

- Corre `python -m cvd perfil clientes-ejemplo.csv --reglas reglas-ejemplo.yml`. Qué observar: qué dimensión concentra más fallas y qué regla es demasiado estricta o demasiado floja

**La idea clave:** Calidad no es perfección: es que el dato sirva para la decisión que se toma con él, y eso se escribe como reglas que se pueden verificar.

### 10. Medir la calidad: tableros, causa raíz y mejora continua

Cómo se convierte la calidad en indicadores, cómo se diseña un tablero de calidad y cómo se llega a la causa raíz para que el error no vuelva.

- El termómetro y la fiebre: medir no cura, pero sin medir no se sabe
- Indicadores de calidad: porcentaje de cumplimiento por regla, por dimensión y por dominio
- Umbrales y semáforos: cuándo un dato es suficientemente bueno (los indicadores a fondo están en «Definir indicadores»)
- El tablero de calidad: qué ve el steward, qué ve el dueño y qué ve el comité
- Causa raíz: los cinco porqués, el diagrama de Ishikawa y el Pareto aplicados a datos
- Corregir en el origen, en el camino o al consumir: costos de cada opción
- Observabilidad de datos (*data observability*): frescura, volumen, esquema y distribución, y los incidentes de datos
- El costo de la mala calidad: la regla del 1-10-100 y por qué hay que tomarla con cautela

**Laboratorios**

- Tablero de calidad: mueve los umbrales de las reglas y mira cómo cambian los semáforos de cada dominio de Alimentos Ejemplo
- Pareto de errores: mira las 5.000 fallas de un mes por causa, quita las dos principales y mira cuánto baja el total
- Los cinco porqués: sigue la cadena de un error de dirección de entrega hasta el formulario de ventas y mira la corrección que lo evita

**Prácticas**

- Corre `python -m cvd calidad --tablero` y luego repite con `--mes anterior`. Qué observar: qué indicadores empeoraron, cuál es la causa raíz más probable y a qué área le toca corregirla
- Instala Great Expectations con `pip install great-expectations` y corre la expectativa de ejemplo del curso. Qué observar: cómo se escribe una expectativa y qué reporte produce cuando falla

**La idea clave:** La calidad se gestiona como un proceso: se mide, se busca la causa raíz y se corrige donde nace el error.

### 11. Datos maestros y de referencia: el cliente único y el producto único

Qué son los datos maestros, por qué los cuentan mal las empresas y cómo funcionan la deduplicación, el registro de oro y los estilos de arquitectura de MDM.

- El mismo cliente con cuatro nombres: Tienda Don José, Tienda «Don José», Cdad. J. José y Don José SA
- Datos maestros, de referencia y transaccionales: tres familias con tres ritmos de cambio
- MDM (*Master Data Management*, gestión de datos maestros): objetivos y dominios típicos
- Deduplicación y resolución de entidades (*entity resolution*): normalizar, comparar, puntuar y decidir
- Coincidencia exacta, difusa y probabilística: distancia de edición, fonética y umbrales
- El registro de oro (*golden record*) y la supervivencia: qué valor gana cuando dos sistemas discrepan
- Estilos de MDM: de registro, consolidado, coexistencia y centralizado; y datos de referencia como países, monedas y unidades
- Producto único: jerarquías, atributos y códigos de barras como el estándar GS1

**Laboratorios**

- Detector de duplicados: mueve el umbral de similitud entre 200 clientes de Alimentos Ejemplo y mira cuántos pares se fusionan, cuántos se pierden y cuántos se fusionan por error
- Registro de oro: elige la regla de supervivencia (el más reciente, el de más confianza, el más completo) y mira qué registro final queda para un mismo cliente

**Prácticas**

- Corre `python -m cvd duplicados clientes-ejemplo.csv --umbral 0.85` y revisa los pares. Qué observar: qué pares son duplicados verdaderos, cuáles son falsos positivos y qué cambia si bajas el umbral

**La idea clave:** Un cliente es uno solo aunque lo guarden diez sistemas: el dato maestro se define, se unifica y se comparte desde un solo lugar.

### 12. Metadatos, catálogo y linaje: saber qué hay, qué significa y de dónde viene

Los datos sobre los datos: glosario de negocio, diccionario, catálogo y el linaje que sigue un número de punta a punta, con los estándares abiertos que existen.

- La etiqueta del frasco y el mapa de la biblioteca: sin ellos, los datos están pero nadie los encuentra
- Metadatos de negocio, técnicos y operativos
- Glosario de negocio y diccionario de datos: la definición de «cliente activo» y sus campos
- El catálogo de datos (*data catalog*): inventario, búsqueda, propietarios, clasificación y etiquetas
- Linaje (*data lineage*): de punta a punta, a nivel de tabla y de columna, y para qué sirve (impacto, auditoría y confianza)
- Estándares abiertos: OpenLineage para el linaje, DCAT y PROV del W3C, y los principios FAIR (encontrables, accesibles, interoperables y reutilizables)
- Metadatos activos y catálogos con IA: descripciones generadas, búsqueda en lenguaje natural y su control

**Laboratorios**

- El viaje de un número: haz clic en «clientes activos» del tablero y sigue su linaje hacia atrás hasta los sistemas de origen, y hacia adelante hasta los informes que se romperían si cambias un campo
- Glosario en conflicto: dos áreas definen «cliente activo» de modo distinto; reconcilia la definición y mira cómo cambian las dos cifras

**Prácticas**

- Abre la demo pública de DataHub y busca un conjunto de datos de ejemplo con su linaje. Qué observar: qué metadatos tiene, quién es su dueño y qué columnas dependen de otras
- Corre `python -m cvd diccionario clientes-ejemplo.csv` y completa el diccionario generado. Qué observar: qué campos no puedes describir y qué dice eso sobre quién es su dueño

**La idea clave:** Un número sin definición ni linaje es una opinión: el catálogo y el linaje son lo que permite confiar en él.

## Parte 4 · Seguridad, arquitectura, IA y herramientas

Cómo se protege y se cumple, qué cambian las arquitecturas modernas y la IA, y con qué plataformas se hace todo esto.

### 13. Clasificación, seguridad, privacidad y retención legal

Cómo se clasifican los datos según su sensibilidad, qué controles les corresponden y qué piden en forma general las leyes de datos personales de América Latina.

- Los sobres de la oficina: público, interno, confidencial y secreto
- Esquemas de clasificación: niveles, etiquetas y quién clasifica; datos personales y datos sensibles
- Controles por nivel: acceso por rol y mínimo privilegio, cifrado, enmascaramiento y seudonimización (a fondo en «Protección de datos»)
- Las leyes de datos personales de la región, en forma general: LGPD de Brasil, la Ley 25.326 de Argentina, la Ley 1581 de Colombia, la LFPDPPP de México, la Ley 29733 de Perú, la Ley 18.331 de Uruguay y la Ley 21.719 de Chile
- Qué piden casi todas: finalidad, consentimiento o base legal, derechos de las personas, seguridad y notificación de incidentes
- Retención legal y tributaria: los plazos de conservación de facturas, contratos y nómina varían por país y se consultan con el área jurídica
- Del cumplimiento al gobierno: registro de tratamientos, evaluaciones de impacto y auditoría
- Seguridad y gobierno no son lo mismo: quién protege y quién decide

**Laboratorios**

- Clasificador: arrastra 20 campos de Alimentos Ejemplo (correo, número fiscal, precio de lista, salario, receta secreta) a su nivel y mira qué controles se activan
- Mapa de leyes: elige un país y mira qué derechos reconoce, qué base legal pide y qué plazo de aviso fija, con la nota de que debe confirmarse con un abogado

**Prácticas**

- Corre `python -m cvd clasificar clientes-ejemplo.csv`. Qué observar: qué columnas detecta como datos personales, cuáles se le escapan y qué control aplicarías a cada una
- Lee el artículo de seguridad y el de incidentes de la ley de datos personales de tu país. Qué observar: a quién hay que avisar y si fija un plazo

**La idea clave:** Cada dato tiene un nivel de sensibilidad y un plazo de vida: la clasificación decide cómo se protege y la ley decide cuánto se guarda.

### 14. Almacén, lakehouse y malla de datos: cómo cambian el ciclo de vida

Qué cambia en el gobierno cuando los datos viven en un data warehouse, un lakehouse o una malla de datos con datos como producto, sin repetir la ingeniería.

- Tres ciudades, tres maneras de gobernar: el almacén ordenado, el lago libre y la malla federada
- Data warehouse y lakehouse: dónde se aplican la calidad, el catálogo y la retención (la construcción está en «Ingeniería de datos»)
- El pantano de datos (*data swamp*): un lago sin catálogo ni dueños
- Malla de datos (*data mesh*): los cuatro principios de Zhamak Dehghani, con gobierno federado y datos como producto
- Datos como producto: dueño, definición, calidad prometida y contrato de datos
- Retención y eliminación en un lakehouse: tablas versionadas, historia de cambios y borrado real
- Tiempo real y nube: datos en movimiento, multi nube y datos fuera del país

**Laboratorios**

- Tres arquitecturas, tres gobiernos: elige una arquitectura y mira quién responde por la calidad, el catálogo y la retención de un conjunto de datos de ventas
- Ficha de un producto de datos: completa dueño, definición, calidad prometida y plazo de actualización de «ventas diarias» y mira si cumple como producto

**Prácticas**

- Corre `python -m cvd calidad --tablero`. Qué observar: qué dominios podrían publicar hoy un producto de datos con calidad prometida
- Lee los cuatro principios de la malla de datos en el artículo de Zhamak Dehghani. Qué observar: cuál ya existe en tu empresa y cuál faltaría

**La idea clave:** La arquitectura cambia dónde viven los datos, pero no quién responde por ellos: el gobierno se diseña junto con la plataforma.

### 15. El ciclo de vida de los datos para IA: entrenar, sintetizar y rendir cuentas

Cómo cambia el ciclo de vida cuando los datos sirven para entrenar o alimentar modelos: procedencia, derechos, sesgos, datos sintéticos y retiro de datos.

- El cocinero que aprende de recetas ajenas: de dónde vienen los datos con que aprende un modelo
- Etapas propias de la IA: recolección, etiquetado, partición en entrenamiento, validación y prueba, uso en producción y reentrenamiento
- Procedencia y derechos: licencias, consentimiento, propiedad intelectual y datos personales en el entrenamiento (la regulación está en «IA responsable»)
- Sesgos que nacen en los datos: muestras no representativas, etiquetas sesgadas y variables sustitutas
- Datos sintéticos: qué resuelven, qué no resuelven y cuándo siguen revelando datos reales
- Documentar los datos: *datasheets for datasets* (hojas de datos para conjuntos de datos) y el estándar de metadatos Croissant
- Cuando un dato debe salir del modelo: supresión, reentrenamiento y desaprendizaje (*machine unlearning*)
- Datos y agentes: el contexto, las bases de conocimiento y los permisos de acceso (a fondo en «Aplicaciones con IA»)

**Laboratorios**

- Partición sin trampa: reparte 1.000 clientes en entrenamiento, validación y prueba, filtra información del futuro y mira cómo el modelo parece mejor de lo que es
- Muestra sesgada: cambia la composición de los datos de entrenamiento y mira cómo cambia la tasa de error de cada grupo
- Ficha del conjunto de datos: completa una hoja de datos para el conjunto de reclamos de clientes y mira qué riesgos quedan sin documentar

**Prácticas**

- Corre `python -m cvd sintetico clientes-ejemplo.csv --n 500` y compara con el original. Qué observar: qué estadísticas se conservan, qué casos raros desaparecen y si algún registro sintético coincide con uno real

**La idea clave:** Un modelo hereda el ciclo de vida de sus datos: si no se sabe de dónde vinieron, con qué derechos y con qué sesgos, no se puede responder por lo que el modelo hace.

### 16. Herramientas de catálogo, calidad y linaje, y el gobierno con IA

Las familias de herramientas con que se gobierna el dato, qué hace cada una, cómo decidir y cómo la IA está cambiando el trabajo de los stewards.

- Qué cubre cada familia: catálogo, calidad, linaje, MDM, privacidad y observabilidad
- Catálogos y gobierno: DataHub y OpenMetadata (código abierto), y Collibra, Alation, Atlan, Microsoft Purview y Unity Catalog como ejemplos del mercado
- Calidad y pruebas de datos: Great Expectations, Soda, las pruebas de dbt y las plataformas de observabilidad
- Linaje abierto: OpenLineage y su conexión con orquestadores y motores de consulta
- MDM: Informatica, Reltio, Profisee, Stibo y SAP MDG como ejemplos
- Criterios de elección: cobertura de fuentes, integración, costo, adopción y dependencia del proveedor
- La IA en el gobierno: documentar columnas, proponer reglas, clasificar datos personales y responder en lenguaje natural, siempre con revisión humana
- Gobernar los propios agentes de IA: qué datos pueden leer y quién lo aprueba (la plataforma está en «Plataforma agéntica empresarial»)

**Laboratorios**

- Matriz de decisión: pondera los criterios que te importan y mira cómo se reordenan las familias de herramientas para Alimentos Ejemplo
- Un día del steward: acepta o rechaza veinte sugerencias de una IA (descripciones, reglas y clasificaciones) y mira cuántos errores dejas pasar si apruebas sin leer

**Prácticas**

- Abre la demo pública de DataHub o la documentación de OpenMetadata y busca cómo se registra una regla de calidad. Qué observar: qué metadatos pide, dónde se ve el resultado y qué parte sería manual en tu empresa

**La idea clave:** La herramienta acelera el gobierno pero no lo reemplaza: sin dueños y sin reglas acordadas, un catálogo es solo un inventario caro.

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

---

# Creación y almacenamiento: lo que se decide cuando el dato nace

*Cuando Gabriela Ferreyra revisó las 100 altas de clientes que los vendedores de Alimentos Ejemplo hicieron en noviembre, 38 traían al menos un campo mal escrito. Casi todo problema de datos nace en el instante en que alguien teclea. Este capítulo explica por qué, cómo se diseña un formulario que no deja entrar un dato sucio, qué cuidar en los datos que capturan solos los sensores y los puntos de venta, dónde conviene guardarlos, cómo se respaldan con sus plazos de pérdida y de recuperación (RPO y RTO) y qué hacer con la hoja de cálculo paralela que nadie gobierna.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ciclo-de-vida-del-dato/03-capturar-y-almacenar.html.

**Gabriela Ferreyra**, jefa de datos de **Alimentos Ejemplo**, descubrió por qué la tabla de clientes está llena de «Nrte», «CENTRO» y teléfonos con diez formatos: nadie lo hizo mal a propósito, el formulario de alta se lo permitió. Revisó las 100 altas de clientes de noviembre de 2026 que hicieron los vendedores y encontró que **38 entraron sucias**, con 43 campos mal escritos. Si el dato nace mal, todo lo que viene después (el ERP, *Enterprise Resource Planning*, planificación de recursos empresariales; el CRM, *Customer Relationship Management*, gestión de la relación con clientes; el almacén de datos, el tablero de Tomás) lo hereda. Este capítulo trata de las dos primeras etapas del ciclo que vimos en el capítulo [2](https://aaramirez.github.io/ciclo-de-vida-del-dato/02-etapas-del-ciclo.html): la **creación o captura** y el **almacenamiento**.

Todo lo del curso es sintético: la empresa, los vendedores y las altas son inventados, y los errores están sembrados a propósito.

## El formulario mal diseñado: cada campo libre es un problema futuro

Piensa en el formulario de papel de un consultorio. Si le pide «Sexo: ____» y deja una línea en blanco, cada paciente escribe a su manera: «F», «femenino», «mujer», «fem.», o lo deja vacío. En cambio, si pone casillas para marcar, el dato sale ordenado. La casilla no hace más inteligente al paciente: **elimina la posibilidad de equivocarse**.

> **Imagínalo así.** La línea en blanco y la casilla. Un campo de texto libre es una línea en blanco: cada persona escribe lo que entiende, y ese lo que entiende se queda para siempre en la base de datos. Una lista cerrada, un calendario o una máscara de formato son casillas: no hacen más listo a quien teclea, hacen imposible el error. Por eso se dice que **cada campo libre es un problema futuro**: el costo no se paga al teclear, se paga cada vez que alguien intenta contar, buscar o unir esos datos.

Alimentos Ejemplo tiene un caso real (sintético) para medirlo. El formulario de alta de clientes que usan los vendedores no revisaba nada, y las 100 altas de noviembre entraron tal como se teclearon. El programa `cvd-ejemplo` las cuenta: **38 de 100 altas entraron con al menos un campo malo**, y en total hay **43 campos con error**. Los errores se reparten así:

| Campo | Errores | Ejemplos de lo que entró |
|---|---|---|
| Teléfono | 9 | `555 012 34567`, `5550123`, `no tiene` |
| Ciudad | 9 | `?`, `Altamira` (de otra región), `Monteverde` |
| Correo | 8 | `n/a`, `ventas.tienda.test`, `ventas@` |
| Número fiscal | 6 | (vacío), `123`, `pendiente` |
| Región | 5 | (vacío), `CENTRO`, `Zona 2`, `norte` |
| Segmento | 3 | `Super`, `otro` |
| Fecha de alta | 3 | `11/15/2026`, `2026-13-02`, `ayer` |

Mira los ejemplos: no son errores sofisticados. Son los de cualquier persona con prisa frente a una pantalla. La fecha `11/15/2026` es válida en un país que escribe mes antes que día, y `2026-13-02` no existe. `Altamira` es una ciudad correcta, pero está en la región Norte y el vendedor la puso en Centro: cada dato por separado parece bien, y juntos no cuadran. El costo aparece después, cuando alguien intenta contar clientes por región y encuentra siete regiones donde hay tres.

## Capturar bien: validación en el origen, listas cerradas, formatos estándar y datos mínimos

La mejor medida de calidad es la más barata: **revisar el dato en el momento en que se teclea**. Esto se llama **validación en el origen** (*validation at the source*) y usa cuatro herramientas:

1. **Listas cerradas** (*closed lists* o desplegables): la región solo puede ser Norte, Centro o Sur; el segmento, uno de cinco. El error es imposible de teclear.
2. **Listas que dependen de otra** (*dependent lists*): al elegir la región Centro, la ciudad solo ofrece Villa Central y Monteverde. Así no hay «Altamira en Centro».
3. **Formatos estándar y máscaras** (*input masks*): la fecha se elige en un calendario y se guarda como `2026-11-15`, el formato de la norma **ISO 8601** de fechas (de la **ISO**, *International Organization for Standardization*, Organización Internacional de Normalización), que se ordena bien y no depende del país. El teléfono sigue una máscara (`555-000-0000` en el ejemplo) y el correo debe tener forma de correo. Para los teléfonos internacionales existe el formato E.164 de la **UIT** (Unión Internacional de Telecomunicaciones).
4. **Datos mínimos** (*data minimization*): no pedir lo que no se necesita. Cada campo extra es una casilla más que se llenará mal y un dato personal más que proteger. Es un principio que casi todas las leyes de protección de datos personales reconocen en alguna forma, y el curso [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/) lo trata a fondo.

*Diagrama: **La captura de las 100 altas de noviembre, sin y con reglas.** Arriba, sin reglas: el vendedor teclea, el formulario no revisa nada y todo llega al ERP, al CRM y al almacén de datos, con 38 altas sucias de 100 y 43 campos con error. Abajo, con reglas: el vendedor teclea, el formulario ofrece listas y calendario (20 errores que no se pueden teclear) y revisa el formato; si no cumple, rechaza y pide corregir (23 errores de formato, en 23 altas); si cumple, el dato entra limpio, con 0 altas sucias de 100. Al pie, la advertencia: la validación revisa la forma, no la verdad.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/03-capturar-y-almacenar.html#03-diagrama-1))

Con las reglas activas, el mismo conjunto de altas queda así: **0 de 100 altas sucias**. De los 43 errores, **20 son imposibles de teclear** (los de las listas y del calendario: ciudad, región, segmento y fecha) y **23 se rechazan** hasta que el vendedor los corrige (teléfono, correo y número fiscal), en 23 altas. El laboratorio te deja prender y apagar cada regla y ver el efecto sobre las 100 altas.

> **Laboratorio interactivo: Formulario con y sin reglas**
>
> Cambia entre «Formulario sin reglas» y «Formulario con reglas», o activa las reglas de una en una. Cada cuadro es una de las 100 altas de noviembre: rojo si entró sucia, azul si el vendedor tuvo que corregirla y verde si entró limpia. Mira cuántas altas sucias entran con solo la regla del teléfono, cuántas con las listas y cuáles son las reglas que más dejan afuera. Abajo puedes escribir un teléfono o un correo y ver si la regla lo dejaría pasar.
>
> Pruébalo tú: escribe un valor y mira si la regla del formulario lo dejaría pasar.
>
> Son las 100 altas de clientes de noviembre de 2026 de Alimentos Ejemplo (datos sintéticos, los mismos de `altas-ejemplo.csv`). Cada cuadro es un alta: haz clic para ver qué campos traía mal. Con todas las reglas activas, el resultado es el de `python -m cvd captura --validar`.
>
> Se usa en la página: https://aaramirez.github.io/ciclo-de-vida-del-dato/03-capturar-y-almacenar.html#03-lab-1

Una advertencia que el propio programa repite: **la validación revisa la forma, no la verdad**. Un teléfono con la máscara correcta pero de otra persona entra igual, y un correo bien escrito puede no existir. Eso solo se evita **confirmando** el dato (por ejemplo, con un código enviado por mensaje de texto (**SMS**, *Short Message Service*) o con un correo de verificación). Por eso conviene combinar la validación con la confirmación en los datos críticos, sin pasarse: cada fricción extra hace que el vendedor abandone el formulario o se invente un valor que pase la regla (el famoso `555-000-0000`).

*Esta sección tiene código; si no programas, lee el primer párrafo de la práctica y salta al laboratorio.*

### Práctica (en la terminal): Mide las 100 altas con y sin validación

Esta práctica usa el proyecto `cvd-ejemplo`, que se descarga y se prepara en el [capítulo 1](https://aaramirez.github.io/ciclo-de-vida-del-dato/01-el-dato-como-activo.html) (y en su `README.md`). Abre una terminal dentro de la carpeta `cvd-ejemplo`. Primero, el formulario **sin** reglas:

```
# Windows (PowerShell)
python -m cvd captura --sin-validar

# macOS y Linux
python3 -m cvd captura --sin-validar
```

Ahora el mismo formulario **con** reglas:

```
# Windows (PowerShell)
python -m cvd captura --validar

# macOS y Linux
python3 -m cvd captura --validar
```

1. En la primera salida, anota cuántas altas entraron sucias y cuántos campos con error hay.
2. Ordena los campos por cantidad de errores. ¿Cuáles tres concentran más?
3. En la segunda salida, mira la columna «qué pasa»: ¿qué campos se «evitan» y cuáles se «rechazan»?
4. Abre `datos/altas-ejemplo.csv` y busca un alta con la región mal escrita. ¿Qué otros campos de esa alta cambiarían con una lista cerrada?

**Qué observar:** sin validar, entran **38 de 100** altas sucias con **43** campos con error, y los campos que más fallan son el teléfono (9), la ciudad (9) y el correo (8), seguidos por el número fiscal (6) y la región (5). Con validar, entran **0 de 100**: **20** errores se vuelven imposibles de teclear (ciudad, región, segmento y fecha, por las listas y el calendario) y **23** se rechazan por formato (teléfono 9, correo 8 y número fiscal 6) en **23 altas** que el vendedor debió corregir. Fíjate en que los errores de listas desaparecen sin costo para nadie, mientras que los de formato obligan a una corrección y fricción. Y lee la última línea de la salida: ninguna de estas reglas sabe si el teléfono es **verdadero**.

## Fuentes automáticas: sensores, registros (*logs*) y puntos de venta

No todo dato lo teclea una persona. La planta de Alimentos Ejemplo tiene **sensores** (*sensors*) que miden la temperatura y el peso en la línea de envasado varias veces por segundo. Cada venta del punto de venta de las tiendas de fábrica queda registrada en el acto. La tienda en línea guarda un **registro** (*log*, un archivo donde un sistema anota cada cosa que pasa, línea por línea y con su hora) de cada pedido. Aquí nadie teclea, así que el error humano de tipeo desaparece, pero **aparecen otros errores**, y también son decisiones que alguien tomó al diseñar la captura:

- **La unidad y la escala.** Un sensor que reporta `37,2` sin decir si son grados Celsius o Fahrenheit es un dato suelto, como vimos en el capítulo [1](https://aaramirez.github.io/ciclo-de-vida-del-dato/01-el-dato-como-activo.html).
- **El reloj.** Cada lectura lleva una hora, y de qué reloj y en qué zona horaria depende de quien configuró el equipo. Las horas se anotan con zona horaria y en un formato estándar como el de la norma [RFC 3339](https://www.rfc-editor.org/rfc/rfc3339) (un **RFC**, *Request for Comments*, «solicitud de comentarios», es el tipo de documento con que se publican los estándares de Internet); si cada sistema tiene su propia zona, no se pueden ordenar los eventos.
- **La frecuencia y el volumen.** Leer cada segundo genera más de 86.000 lecturas por día y por sensor. ¿Se guardan todas, o solo un promedio por minuto? Lo que no se guarda no se recupera, y lo que se guarda todo cuesta disco y complica la **retención** (*retention*, cuánto tiempo se guarda cada dato y por qué), que veremos en el capítulo [5](https://aaramirez.github.io/ciclo-de-vida-del-dato/05-archivo-retencion-eliminacion.html).
- **La calibración y las fallas.** Un sensor descalibrado mide mal con total regularidad; un sensor desconectado no genera datos, y la ausencia pasa inadvertida si nadie la vigila. Para los datos de máquinas, un hueco en la serie es tan importante como un valor raro.
- **Los duplicados por reconexión.** Un punto de venta que pierde la conexión guarda las ventas en local y las envía al volver; si el envío se repite, la misma venta llega dos veces.

*Diagrama: **Las fuentes automáticas de Alimentos Ejemplo.** A la izquierda, tres fuentes que generan líneas con hora: un sensor de la línea de envasado (por ejemplo, «37,2 °C · 10:15:03»), el punto de venta («1 caja · 10:15:07») y el registro de la tienda en línea («pedido nuevo · 10:15:09»). Las tres llegan a un colector que recibe y ordena, y de allí a un almacenamiento. Debajo, un recuadro recuerda las decisiones que nadie tecleó pero alguien tomó: la unidad, la zona horaria, cada cuánto se lee y qué se guarda y por cuánto tiempo.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/03-capturar-y-almacenar.html#03-diagrama-2))

La lección es la misma que con el formulario: **en la captura automática la validación también va en el origen**. Se revisa que la lectura esté en un rango posible, que traiga unidad y hora, y que llegue con la frecuencia esperada. Cómo se mueven esos datos del sensor al almacén (colas, flujos en tiempo real) lo explica el curso [Ingeniería de datos](https://aaramirez.github.io/ingenieria-de-datos/02-fuentes-e-ingesta.html).

## Dónde se guarda: bases operativas, hojas de cálculo, archivos y la nube

Una vez capturado, el dato necesita un lugar donde vivir, y la elección importa porque cada lugar trae sus propias reglas. Cuatro son los más comunes:

- **Bases operativas** (*operational databases*): el almacén detrás del ERP y del CRM. Permisos por rol, historial de cambios, reglas que impiden registros incompletos y copias a cargo de **TI** (tecnologías de la información, el área de sistemas). Un buen lugar para los datos en uso diario. El modelo relacional y **SQL** (*Structured Query Language*, lenguaje de consulta estructurado, el que se usa para pedirle datos a una base) están en el curso [Bases de datos](https://aaramirez.github.io/bases-de-datos/01-por-que-una-base-de-datos.html).
- **Hojas de cálculo** (*spreadsheets*): cómodas y flexibles, y sin las garantías de una base: los permisos son por archivo, el historial no es confiable y las copias dependen de quien las creó.
- **Archivos sueltos** (*flat files*): **CSV** (*Comma-Separated Values*, valores separados por comas, una tabla en texto plano), PDF, documentos en carpetas compartidas. Buenos para intercambiar y para guardar documentos; sin reglas de calidad y con versiones que se duplican.
- **La nube** (*cloud*): bases y almacenamiento que opera un proveedor. Los grandes proveedores, como **AWS** (*Amazon Web Services*), publican un **modelo de responsabilidad compartida** (*shared responsibility model*): ellos cuidan la infraestructura, y la empresa sigue siendo responsable de sus datos, de quién entra y de cuánto tiempo se guardan (por ejemplo, el [modelo de AWS](https://aws.amazon.com/compliance/shared-responsibility-model/), uno entre varios proveedores que lo documentan). Mover datos a la nube no mueve la responsabilidad.

*Diagrama: **Cuatro lugares donde se guardan datos.** Cuatro tarjetas: la base operativa (ERP y CRM, con permisos por rol, historial de cambios y copias a cargo de TI), la hoja de cálculo (clientes_vip_final_v3.xlsx, con permisos por archivo, sin historial fiable y copia a criterio de su autor), los archivos sueltos (CSV y PDF en carpetas, con permisos por carpeta y sin reglas de calidad) y la nube (infraestructura del proveedor, pero la empresa decide quién entra y cuánto se guarda). Cada tarjeta lleva una etiqueta de cuánto gobierno tiene: gobernada, sin gobierno, poco gobierno o depende de ti.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/03-capturar-y-almacenar.html#03-diagrama-3))

Ningún lugar es «malo» por sí mismo. La pregunta que hace el **gobierno del dato** (*data governance*, el conjunto de decisiones, roles y reglas que dicen quién decide qué sobre cada dato) es otra: **¿alguien sabe qué hay en cada uno, de quién es y cuánto tiempo se queda?** Una hoja de cálculo bien cuidada es mejor que una base abandonada.

## Copias de seguridad, replicación y recuperación ante desastres: RPO y RTO

Todo lo que se guarda puede perderse: un disco se daña, alguien borra por error, un programa corrompe una tabla, un **ransomware** (*ransomware*, programa malicioso que cifra los datos y pide un rescate) los bloquea o se incendia la sala de servidores. Tres ideas distintas protegen contra esos riesgos, y se confunden a menudo:

- La **copia de seguridad** (*backup*) es una copia del dato en un momento dado, guardada aparte y con historia, para volver a un estado anterior. Protege de errores y de ataques, porque la copia de ayer no cambia aunque hoy se borre algo.
- La **replicación** (*replication*) mantiene una segunda copia que se actualiza casi al instante en otro lugar. Protege de que se caiga un equipo o una sede, pero **replica también los errores**: si alguien borra una tabla, el borrado se copia. No reemplaza a la copia de seguridad.
- La **recuperación ante desastres** (*disaster recovery*, DR) es el plan completo para volver a operar cuando falla algo grave: qué se restaura, en qué orden, dónde y quién lo hace. Una práctica muy extendida, conocida como **regla 3-2-1**, recomienda tener tres copias, en dos tipos de medio y una de ellas fuera de la sede principal.

Para decidir cuánta protección hace falta se usan dos medidas, que son **de este curso** y se definen aquí una vez:

- El **RPO** (*Recovery Point Objective*, objetivo de punto de recuperación) es **cuántos datos aceptas perder**, medido en tiempo: «hasta las últimas 24 horas». Es una meta que se fija de antemano y mira hacia atrás: la distancia máxima que se acepta entre la última copia buena y el momento de la falla. Lo que se pierde de verdad en una falla concreta son los **datos perdidos** (la ventana entre la última copia y la falla), y debe quedar dentro del RPO.
- El **RTO** (*Recovery Time Objective*, objetivo de tiempo de recuperación) es **cuánto tiempo aceptas estar caído**: «volver a operar en 8 horas». Mira hacia adelante: desde la falla hasta que el servicio funciona de nuevo.

Las dos definiciones, con esos mismos nombres, aparecen en el glosario del **NIST** (*National Institute of Standards and Technology*, Estados Unidos), [sobre RPO](https://csrc.nist.gov/glossary/term/recovery_point_objective) y en el [de RTO](https://csrc.nist.gov/glossary/term/recovery_time_objective). Cada uno cuesta: bajar el RPO exige copias más frecuentes o replicación, y bajar el RTO exige sistemas en espera, y ambos cuestan más dinero cuanto más cerca de cero.

En Alimentos Ejemplo, TI (el **custodio** del dato, *data custodian*, quien opera y protege los sistemas donde viven los datos sin decidir sobre ellos; en la empresa es Ricardo Sandoval) hace una **copia completa diaria a las 02:00** y la replica a otra sede. Con eso el **RPO es de hasta 24 horas**: si el sistema falla justo antes de la próxima copia, se pierde el trabajo de un día. La empresa recibe unos **230 pedidos por hora** entre las 7:00 y las 19:00, y cada pedido vale unos US$100 (US$8,3 millones de ventas de noviembre de 2026 entre 83.300 pedidos). Si el ERP falla a las 15:00, la última copia es de las 02:00: la ventana de datos perdidos es de 13 horas de reloj, dentro del objetivo de 24. Como los pedidos entran de 7:00 a 19:00, se pierden las ventas de 7:00 a 15:00, 8 horas con pedidos: **1.840 pedidos**, unos US$184.000. Si, además, restaurar toma 8 horas, durante ese tiempo no se pueden registrar otros 920 pedidos (de 15:00 a 19:00).

*Diagrama: **El RPO y el RTO sobre un día de Alimentos Ejemplo.** Una línea de 24 horas con el horario de pedidos de 7:00 a 19:00. La copia completa se hace a las 02:00 y el sistema falla a las 15:00. El RPO es el objetivo (hasta 24 horas); los datos perdidos de este caso son 13 horas de reloj desde la copia hasta la falla, de las cuales 8 (de 7:00 a 15:00) tienen pedidos: 1.840 pedidos perdidos con 230 por hora. El RTO es el tiempo hasta que vuelve el servicio: con una restauración de 8 horas, vuelve a las 23:00, y entre las 15:00 y las 19:00 no se pueden tomar 920 pedidos más. Al pie: el RPO mira hacia atrás y el RTO hacia adelante.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/03-capturar-y-almacenar.html#03-diagrama-4))

Ahora mueve tú las palancas. El laboratorio te deja cambiar la frecuencia de la copia, la hora de la falla y el plan de recuperación, y ver cuántos pedidos se pierden.

> **Laboratorio interactivo: RPO y RTO**
>
> Mueve la frecuencia de la copia de seguridad (de una vez al día a copia continua), la hora en que falla el sistema y el plan de recuperación. La línea de 24 horas muestra las copias, la falla, las horas de ventas perdidas y el tiempo sin servicio; los recuadros cuentan los pedidos perdidos y los que no se pueden tomar. Prueba una falla a las 18:30 con la copia diaria y luego pasa a copia cada hora, y compara cuántos pedidos se salvan.
>
> Alimentos Ejemplo recibe unos 230 pedidos por hora entre las 7:00 y las 19:00 y cada pedido vale unos US$100 (US$8,3 millones en noviembre de 2026 entre 83.300 pedidos). Hoy hay una copia completa diaria a las 02:00 y una réplica en otra sede: el RPO es de hasta 24 horas. Los tiempos de recuperación de cada plan son supuestos del laboratorio, no mediciones de una empresa real. Si el sistema falla de madrugada, de noche o a las 7:00 no se pierde ninguna venta porque nadie hacía pedidos.
>
> Se usa en la página: https://aaramirez.github.io/ciclo-de-vida-del-dato/03-capturar-y-almacenar.html#03-lab-2

Dos observaciones finales. **Una copia que nunca se probó no es una copia**: la única forma de saber el RTO real es restaurar de verdad, de vez en cuando, y medir cuánto tardó. Y los números del laboratorio para cada plan de recuperación (8 horas, 4 horas, 15 minutos) son **supuestos** para aprender; el RTO de tu empresa se mide, no se supone. Las bases de datos tienen sus propios mecanismos de respaldo y recuperación, que enseña el curso [Bases de datos](https://aaramirez.github.io/bases-de-datos/11-transacciones-y-recuperacion.html).

### Práctica (en el navegador): Lee cómo definen RPO y RTO las fuentes públicas

No necesitas registrarte. Abre el [glosario del NIST sobre RPO](https://csrc.nist.gov/glossary/term/recovery_point_objective) y el [de RTO](https://csrc.nist.gov/glossary/term/recovery_time_objective), y la [guía de opciones de recuperación ante desastres de AWS](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html).

1. Copia en una línea cómo define cada glosario el RPO y el RTO.
2. En la guía de AWS, busca las cuatro estrategias de recuperación (de la más barata y lenta a la más cara y rápida) y anota qué RPO y qué RTO típico da cada una.
3. Elige la estrategia que correspondería a Alimentos Ejemplo si quisiera bajar el RPO de 24 horas a una hora y justifica por qué.

**Qué observar:** que el RPO y el RTO se definen como **objetivos** (lo que se quiere lograr) y no como mediciones, que cada estrategia más rápida cuesta más, y que ninguna guía dice cuál elegir: eso lo decide cada empresa según lo que le cuesta una hora de ventas perdida y una hora sin servicio. Ten presente que las guías de los proveedores describen sus propios productos.

## La hoja de cálculo paralela: el almacén que nadie gobierna

Sebastián, Marcela, Valeria y casi todos tienen una. En el área comercial de Alimentos Ejemplo es **`clientes_vip_final_v3.xlsx`**: una hoja de cálculo que alguien armó hace dos años exportando clientes del CRM, a la que fue agregando columnas («categoría», «descuento especial», «cumpleaños»), que se manda por correo y de la que existe también la `_final_v2` y la `_final_v3_NUEVA`. Marcela la usa porque el CRM no tiene una columna para el descuento que acordó con cada cliente grande.

Esa hoja no es un capricho: **existe porque una necesidad real no estaba cubierta**. Sin embargo, es un almacén de datos que nadie gobierna y que reúne casi todos los problemas del capítulo:

- **No tiene dueño nombrado** (el **dueño del dato**, *data owner*, es la persona del negocio que responde por él) **ni permisos reales**: quien la recibe por correo puede copiarla, y la copia circula sin que nadie sepa cuántas hay.
- **No tiene historial confiable**: nadie sabe quién cambió qué ni cuándo.
- **Envejece.** Es una foto del CRM de hace dos años, que sigue circulando como si fuera actual.
- **Contiene datos personales** (los cumpleaños y los teléfonos de los clientes) sin que la empresa sepa que están ahí. Cuando un cliente pida borrar sus datos, la hoja no aparece en ningún inventario (capítulo [5](https://aaramirez.github.io/ciclo-de-vida-del-dato/05-archivo-retencion-eliminacion.html)).
- **Alimenta decisiones**: una campaña se hizo con esa lista, no con el CRM.

La reacción típica, **prohibir las hojas**, no funciona: la necesidad sigue y la hoja vuelve con otro nombre. Lo que sí funciona se parece más a lo que haría Gabriela: primero **inventariar** (saber cuáles hay y qué datos tienen), después **entender la necesidad** (¿qué le falta al CRM?: un campo para el descuento), luego **ofrecer un camino mejor** (agregar ese campo y compartir un informe con permisos) y, por último, **retirar la hoja con fecha**. Una hoja que sigue viva debe tener dueño, fecha y lugar en el **catálogo de datos** (*data catalog*, el inventario donde se anota qué datos existen, qué significan y quién responde por ellos). En el capítulo [4](https://aaramirez.github.io/ciclo-de-vida-del-dato/04-usar-y-transformar.html) veremos qué le pasa a un dato cuando se copia, y en el [12](https://aaramirez.github.io/ciclo-de-vida-del-dato/12-metadatos-catalogo-linaje.html), cómo se inventaría.

## Cuando la IA captura: transcripciones, lectura de documentos y formularios por voz

La **inteligencia artificial** (IA, *artificial intelligence*, programas que aprenden de ejemplos para reconocer voz, texto o imágenes) está cambiando **cómo nacen los datos**. Tres casos ya comunes, que en Alimentos Ejemplo podrían verse así:

- **Transcripciones.** Una llamada al servicio de atención se convierte en texto automáticamente. El texto es un dato nuevo, derivado del audio, que puede traer errores en nombres propios y en cifras.
- **Lectura de documentos.** Un modelo lee la factura en PDF de un proveedor y extrae el número, la fecha y el total para cargarlos al ERP. Es la **captura inteligente de documentos** (*intelligent document processing*): convierte un dato no estructurado en uno estructurado.
- **Formularios por voz.** Un vendedor en la calle le dice a su teléfono «alta de cliente: Tienda La Esperanza, calle 40 número 12» y el sistema llena el formulario.

La IA es rápida y barata, pero **captura con errores que no parecen errores**: un modelo puede leer «1.000» como «1,000» (mil o uno con tres decimales, según el país), confundir un 5 con un 6, o inventar un campo que no estaba en el documento y presentarlo con total seguridad. Las reglas del capítulo valen igual, con cuatro ajustes:

1. **Se validan igual que lo tecleado**: la misma máscara, las mismas listas y los mismos rangos. El dato que sale de un modelo es una entrada más, y no merece más confianza que la de un vendedor apurado.
2. **Se conserva el original** (el audio, el PDF) junto al dato extraído, para poder revisar cuando algo no cuadre, sujeto a un plazo de retención como cualquier otro dato: en el calendario de ejemplo del curso, una grabación de llamada se retiene 1 año (plazo ilustrativo).
3. **Se mide la confianza y se revisa a una persona lo dudoso**: lo que el modelo lee con baja seguridad no entra solo.
4. **Se piensa en la privacidad**: una voz o un documento escaneado son datos personales, y la persona debió saber que se grababa y para qué. Las normas de cada país varían, y se confirman con el área jurídica.

La captura con IA no cambia la idea del capítulo: **el dato nace una vez, y lo que se decide en ese instante lo heredan todos los sistemas que vienen después**. El ciclo de los datos para entrenar modelos tiene su propio capítulo, el [15](https://aaramirez.github.io/ciclo-de-vida-del-dato/15-datos-para-ia.html).

*Diagrama: **Cuánto cuesta corregir un mismo error según dónde se descubre.** Cinco peldaños que suben de izquierda a derecha: en el formulario (una persona, un campo), en el ERP y el CRM (buscar y corregir en cada sistema), en el almacén de datos (corregir la carga y repetirla), en un informe (avisar a quienes ya usaron la cifra) y en una auditoría (explicar, revisar todo lo anterior y, a veces, pagar). Cada peldaño es más alto que el anterior: más gente, más sistemas, más tiempo y más explicaciones.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/03-capturar-y-almacenar.html#03-diagrama-5))

La idea clave: **Corregir un dato en el origen cuesta centavos; corregirlo cuando ya está en cinco sistemas cuesta una auditoría.**

### Pruébate

- **¿Por qué se dice que cada campo de texto libre es un problema futuro?**
  Respuesta: Porque cada persona escribe lo que entiende, y esas variantes («Nrte», «CENTRO», «norte») quedan en la base. El costo se paga después, cada vez que alguien quiere contar, buscar o unir esos datos.
- **En las 100 altas de noviembre, ¿cuántas entraron sucias sin validación y cuántas con validación?**
  Respuesta: 38 de 100 sin validación, con 43 campos con error; con validación, 0 de 100. De los 43 errores, 20 eran imposibles de teclear (listas y calendario) y 23 se rechazaron por formato en 23 altas.
- **¿Por qué la validación no basta para tener datos verdaderos?**
  Respuesta: Porque revisa la forma y no la verdad: un teléfono con el formato correcto pero de otra persona entra igual. Para eso hace falta confirmar el dato, por ejemplo con un código por mensaje.
- **¿Qué diferencia hay entre una copia de seguridad y una replicación?**
  Respuesta: La copia es una foto del dato en un momento dado, guardada aparte y con historia, y sirve para volver atrás. La replicación mantiene una segunda copia al día en otro lugar, y por eso replica también los errores y los borrados: no reemplaza a la copia.
- **Con una copia diaria a las 02:00 y una falla a las 15:00, ¿cuántos pedidos se pierden y cómo se relaciona eso con el RPO y el RTO?**
  Respuesta: Se pierden las ventas de 7:00 a 15:00: 8 horas con pedidos por 230 por hora, es decir 1.840 pedidos (en 13 horas de reloj de datos perdidos). Esa pérdida queda dentro del RPO, que es el objetivo de hasta 24 horas. El RTO es otra cosa: cuánto tarda en volver el servicio.
- **¿Por qué prohibir las hojas de cálculo paralelas casi nunca funciona?**
  Respuesta: Porque existen para cubrir una necesidad real. Es mejor inventariarlas, entender qué le falta al sistema oficial, ofrecer un camino mejor y retirar la hoja con una fecha.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el **tiempo universal coordinado** (UTC) y qué problemas causa el cambio de horario de verano al ordenar eventos de sensores de varias zonas?
   Pista: busca «UTC vs hora local horario de verano».
2. ¿Qué es una **expresión regular** (*regular expression*) y cómo se usa para revisar el formato de un correo o un teléfono?
   Pista: busca «regex qué es explicación sencilla».
3. ¿Cómo funciona un **código de verificación por mensaje de texto** y qué problemas de seguridad tiene?
   Pista: busca «verificación en dos pasos SMS riesgos».
4. ¿Qué es una **copia inmutable** (*immutable backup*) y cómo ayuda contra un ransomware?
   Pista: busca «backup inmutable WORM ransomware».
5. ¿Qué es el **reconocimiento óptico de caracteres** (OCR) y en qué se diferencia de leer un documento con un modelo de lenguaje?
   Pista: busca «OCR vs IDP procesamiento inteligente de documentos».

### Para saber más

- [MDN Web Docs (Mozilla Developer Network, la documentación web de Mozilla): validación de formularios (inglés)](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms/Form_validation) · referencia
- [NIST: glosario, Recovery Point Objective (inglés)](https://csrc.nist.gov/glossary/term/recovery_point_objective) · referencia
- [NIST: glosario, Recovery Time Objective (inglés)](https://csrc.nist.gov/glossary/term/recovery_time_objective) · referencia
- [NIST SP 800-34: guía de planes de contingencia de sistemas de información (inglés)](https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final) · referencia
- [AWS: opciones de recuperación ante desastres en la nube (inglés)](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html) · referencia
- [RFC 3339: fechas y horas en Internet (inglés)](https://www.rfc-editor.org/rfc/rfc3339) · referencia
- [«Bases de datos»: transacciones y recuperación](https://aaramirez.github.io/bases-de-datos/11-transacciones-y-recuperacion.html) · curso hermano
- [«Ingeniería de datos»: fuentes e ingesta](https://aaramirez.github.io/ingenieria-de-datos/02-fuentes-e-ingesta.html) · curso hermano

---

# Uso, compartición y transformación: cuando el dato se mueve y cambia

*Cuando Gabriela Ferreyra sigue la cifra de «clientes activos» hasta su origen descubre que no la falsifica nadie: cada paso cambió un poquito su significado y ninguno dejó rastro. Este capítulo explica qué le pasa a un dato cuando se comparte, se copia y se transforma, cómo se acuerda lo que se puede hacer con él, qué es un contrato de datos y qué cambia cuando muchas más personas, y una IA, le hacen preguntas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ciclo-de-vida-del-dato/04-usar-y-transformar.html.

**Gabriela Ferreyra**, jefa de datos y gobierno del dato de **Alimentos Ejemplo** (una empresa ficticia, con datos sintéticos), ya sabe que Finanzas cuenta 200.000 clientes activos y Comercial, 231.500. Esta semana hace lo que haría un detective: toma la cifra del tablero «Ventas · noviembre 2026» de **Tomás Quintero** y la sigue hacia atrás, paso por paso, hasta el sistema donde nació. Lo que encuentra no es un error grande sino cinco pequeños, cada uno razonable, y ninguno anotado en ninguna parte. Este capítulo trata de esa parte del ciclo en la que el dato **se mueve y cambia**: las etapas de **uso y compartición** y de **transformación**, la tercera y la cuarta de las siete que presenta el capítulo [2](https://aaramirez.github.io/ciclo-de-vida-del-dato/02-etapas-del-ciclo.html). Cómo nace y se guarda se vio en el capítulo [3](https://aaramirez.github.io/ciclo-de-vida-del-dato/03-capturar-y-almacenar.html); cómo se archiva y se borra, en el [5](https://aaramirez.github.io/ciclo-de-vida-del-dato/05-archivo-retencion-eliminacion.html).

## La receta que se copia de mano en mano: qué le pasa al dato cuando cambia de dueño

> **Imagínalo así.** La receta de la abuela. La abuela dicta «un poco de sal»; la tía la copia como «una cucharada»; la prima, que no tiene cucharas, la pasa a gramos; el primo la teclea en una hoja y borra «hasta que se vea bien». Cuatro copias después la receta sigue pareciendo la misma, pero sabe distinto, y nadie sabe en cuál copia cambió. Con los datos pasa igual: cada persona o programa que lo toma lo interpreta, lo ajusta y lo pasa.

Un dato tiene un **dueño del dato** (*data owner*), la persona del negocio que responde por él y decide quién lo usa. Mientras vive en su sistema de origen (el **ERP**, *Enterprise Resource Planning*, planificación de recursos empresariales; o el **CRM**, *Customer Relationship Management*, gestión de la relación con clientes), su significado es claro porque lo rodea el contexto: quién lo capturó, con qué formulario, bajo qué regla. Cuando viaja a otro sistema, otra hoja o otro informe, ese contexto se queda atrás si nadie lo lleva. Un número de 200.000 sin su definición es un número que cada lector completa a su manera.

Por eso en gobierno del dato se habla de **linaje** (*data lineage*): el registro del camino que recorre un dato desde su origen hasta cada lugar donde se usa, con lo que le pasó en cada paso. Es el equivalente a la libreta donde alguien anotó cada copia de la receta. El linaje a fondo, con sus estándares, es del capítulo [12](https://aaramirez.github.io/ciclo-de-vida-del-dato/12-metadatos-catalogo-linaje.html); aquí basta una idea: **cada vez que el dato cambia de sistema o de forma debe quedar anotado qué cambió, por qué y quién lo mantiene**.

El linaje de «clientes activos» en Alimentos Ejemplo es corto y por eso sirve de modelo. Las tablas `erp.facturas` (del ERP, de Finanzas) y `crm.cuentas` (del CRM, de Comercial) entran a una **carga nocturna** a las 02:00 que las lleva al **almacén de datos** (*data warehouse*), a las tablas `dw.dim_cliente` y `dw.fact_ventas`. De ahí sale una vista, `dw.v_clientes_activos`, y tres consumidores la leen: la tarjeta «Clientes activos» del tablero de Tomás, el informe «Cierre mensual de Finanzas» y el modelo «Riesgo de abandono» del equipo de analítica. Si la definición de la vista cambia, cambian las tres cosas a la vez, y los tres consumidores deberían enterarse.

*Diagrama: **El viaje de «clientes activos».** De arriba abajo: las tablas de origen (`erp.facturas` y `crm.cuentas`), la carga nocturna de las 02:00, las dos tablas del almacén, la vista `dw.v_clientes_activos` y los tres consumidores (la tarjeta del tablero de Tomás, el informe «Cierre mensual de Finanzas» y el modelo «Riesgo de abandono»). Una banda inferior recuerda que cada flecha debe tener su ficha de rastro: qué cambia, por qué y quién la mantiene.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/04-usar-y-transformar.html#04-diagrama-1))

El primer laboratorio reproduce el viaje de la cifra con cinco pasos reales y te deja decidir, paso por paso, si se hace con rastro o sin él.

> **Laboratorio interactivo: Teléfono descompuesto**
>
> La cifra de «clientes activos» pasa por cinco transformaciones: derivar la regla de «activo», unificar duplicados, enriquecer con la región, agregar por periodo y anonimizar para analítica. En cada paso elige «con rastro» (una ficha dice qué se hizo y con qué regla) o «sin rastro» (alguien lo hace de memoria). Mira en qué paso cambia el significado y cuánto se aleja la cifra final de los 200.000 correctos. Con todos los pasos sin rastro llegas a 231.500, la cifra de Comercial.
>
> Es el viaje de «clientes activos» de Alimentos Ejemplo (empresa ficticia, datos sintéticos). Cada paso puede hacerse «con rastro» (una ficha dice qué se hizo, con qué regla y quién) o «sin rastro» (alguien lo hace de memoria). Los 31.500 de diferencia son los del caso del curso: 12.600 clientes sin compras en un año que siguen marcados «activo» y 18.900 registros duplicados.
>
> Se usa en la página: https://aaramirez.github.io/ciclo-de-vida-del-dato/04-usar-y-transformar.html#04-lab-1

Lo que muestra el laboratorio es lo más importante del capítulo: **la mala cifra casi nunca viene de una equivocación grande**. Viene de una cadena de decisiones razonables que nadie escribió. Y el costo de no haberlas escrito aparece mucho después, el día en que dos informes no coinciden y hay que reconstruir de memoria qué se hizo.

## Compartir: dentro del área, entre áreas, con terceros y con reguladores

**Compartir** un dato es darle acceso a alguien que no es su dueño. Cuanto más lejos del dueño está quien lo recibe, más condiciones se piden y menos control queda. Conviene distinguir cuatro destinos:

- **Dentro del área.** Comercial comparte la lista de clientes con sus vendedores. El dueño es el mismo, el acceso se da por rol (cada persona ve lo que su puesto necesita) y el dato aparece en el **catálogo de datos** (*data catalog*), el inventario donde se anotan qué datos existen, qué significan y quién responde por ellos.
- **Entre áreas.** Finanzas y Comercial usan la misma cifra de clientes. Se pide al dueño del **dominio de datos** (*data domain*, un área temática de datos con un responsable, como cliente, producto o proveedor) y, sobre todo, se usa **una definición compartida**: sin ella, compartir el número es compartir el desacuerdo.
- **Con terceros.** Un proveedor de reparto necesita las direcciones de entrega. Aquí se firma un contrato, se declara la finalidad, se entrega solo lo necesario y se acuerda qué pasa al terminar (devolver o borrar). Lo que no queda escrito no se puede exigir.
- **Con reguladores.** La autoridad tributaria o un supervisor piden información. Es una obligación, no una decisión comercial: se entrega lo que la norma exige, ni más ni menos, y se deja registro de qué se envió, cuándo y quién lo aprobó.

*Diagrama: **Cuatro formas de compartir.** Cuatro columnas de izquierda a derecha, de más cerca a más lejos del dueño: dentro del área, entre áreas, con terceros y con reguladores. Cada una trae un ejemplo de Alimentos Ejemplo y tres cosas que se exigen. Una flecha superior indica que, cuanto más lejos va el dato, más condiciones y menos control.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/04-usar-y-transformar.html#04-diagrama-2))

Dos aclaraciones. Primera: **no todo dato se comparte igual**. Un agregado de ventas por mes (nivel Interno) viaja casi sin trámite; el correo de un cliente (Confidencial, porque es un dato personal) exige condiciones; la fórmula de una receta (Secreto) casi nunca sale. Esos niveles de clasificación se explican en el capítulo [13](https://aaramirez.github.io/ciclo-de-vida-del-dato/13-seguridad-y-cumplimiento.html). Segunda: lo que cada ley de datos personales exige para compartir con un tercero o con una autoridad cambia por país y se confirma con el área jurídica; el curso de [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/) las recorre a fondo.

> **Laboratorio interactivo: ¿Se puede compartir?**
>
> Elige un dato (por ejemplo, el correo y el teléfono de los clientes), un destino (otra área, un proveedor o un regulador) y un propósito (operar, hacer algo distinto o cumplir la ley). El laboratorio muestra el nivel de sensibilidad, el dueño que debe aprobar y las condiciones que se exigen. El botón «El caso de Andrea Salas» deja puesto el ejemplo que se estudia más abajo.
>
> Alimentos Ejemplo es una empresa ficticia y los datos son sintéticos. Las condiciones son una regla de ejemplo del curso: lo que exige la ley de cada país se confirma con el área jurídica. Los niveles son los de la clasificación del capítulo 13: Público, Interno, Confidencial y Secreto.
>
> Se usa en la página: https://aaramirez.github.io/ciclo-de-vida-del-dato/04-usar-y-transformar.html#04-lab-2

## Acuerdos de uso, contratos de datos (*data contracts*) y licencias

Un dato se comparte sobre la base de un acuerdo. Hay tres clases, de la más informal a la más precisa.

Un **acuerdo de uso** (*data sharing agreement*) es un texto, interno o con un tercero, que dice para qué se puede usar un conjunto de datos, quién puede verlo, cuánto tiempo y qué pasa al terminar. Es la política de retención y de acceso del capítulo [7](https://aaramirez.github.io/ciclo-de-vida-del-dato/07-roles-y-politicas.html) puesta en el caso concreto de una entrega.

Una **licencia** (*license*) es el permiso, con condiciones, para usar un dato que es de otro. Se ve sobre todo cuando se publican o se reciben datos de fuera: datos abiertos de un gobierno, listas de precios de un proveedor, información de una asociación sectorial. Existen licencias pensadas para datos, como las de [Creative Commons](https://creativecommons.org/share-your-work/cclicenses/) y las de [Open Data Commons](https://opendatacommons.org/licenses/), que dicen si se puede copiar, modificar, usar con fines comerciales y si hay que citar al autor. La regla práctica: **antes de mezclar un dato de fuera con los propios, lee qué permite su licencia**.

Un **contrato de datos** (*data contract*) es un acuerdo escrito, entre quien produce un conjunto de datos y quienes lo consumen, sobre qué significa, qué forma tiene, qué calidad se promete y cómo se avisan los cambios. Es la misma idea que un contrato de servicios, aplicada a una tabla o a una vista. Sirve para el problema que acabas de ver: si el productor cambia la definición de «activo» y los consumidores no se enteran, las cifras se rompen sin que nadie lo decida.

*Diagrama: **La ficha de un contrato de datos.** A la izquierda, el productor (la oficina de datos, que mantiene la vista `dw.v_clientes_activos`) dice «yo prometo». A la derecha, los consumidores (el tablero de Tomás, Finanzas y la analítica) dicen «yo dependo». En el centro, seis partes del contrato «clientes activos», versión 1.0: qué significa, estructura, calidad prometida, servicio, equipo responsable y reglas de cambio.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/04-usar-y-transformar.html#04-diagrama-3))

Un contrato bien hecho tiene seis partes. **Qué significa**: la definición de negocio («cliente único con al menos una factura en los últimos 12 meses»). **Estructura**: las columnas, sus tipos y la llave que identifica cada fila. **Calidad prometida**: las reglas que se cumplen (por ejemplo, sin duplicados) y su semáforo. **Servicio**: cada cuánto se actualiza y a qué hora; en la jerga se llama **SLA** (*Service Level Agreement*, acuerdo de nivel de servicio). **Equipo**: quién es el dueño y quién el ***data steward*** (la persona responsable del significado y la calidad del dato). **Cambios**: con cuánta anticipación se avisa y cómo se numeran las versiones, para que un cambio que rompe a los consumidores sea una versión nueva y no una sorpresa.

Hay un estándar abierto para escribirlos: el **Open Data Contract Standard** (ODCS, estándar abierto de contratos de datos), del proyecto **Bitol** (la comunidad abierta que lo mantiene), que se publica bajo la fundación **LF AI & Data** (*Linux Foundation AI & Data*, la fundación de software abierto para inteligencia artificial y datos). Describe el contrato como el acuerdo entre un productor y sus consumidores, y sus secciones (fundamentos, esquema, calidad, SLA y equipo, entre otras) son las mismas seis ideas de arriba; a diciembre de 2026 su versión vigente es la 3.2.0. Con un contrato así escrito, una herramienta puede comprobar automáticamente si la tabla lo cumple, y por eso la idea se convierte en **producto de datos** (*data product*, un conjunto de datos publicado con dueño, contrato y calidad prometida para que otros lo consuman) en el capítulo [14](https://aaramirez.github.io/ciclo-de-vida-del-dato/14-arquitecturas-y-ciclo-de-vida.html). Lo que se publica de un estándar cambia; la página oficial de la práctica siguiente manda sobre este texto.

### Práctica (en el navegador): Lee un contrato de datos de verdad

Abre en el navegador la página del estándar ODCS (enlace abajo). No necesitas cuenta ni instalar nada.

1. Abre la [documentación de ODCS](https://bitol-io.github.io/open-data-contract-standard/latest/home) y busca el índice de secciones.
2. Localiza las secciones de fundamentos, esquema, calidad de datos, SLA y equipo.
3. Compara con la figura del contrato: ¿cuál de las seis partes de Alimentos Ejemplo corresponde a cada sección? ¿Cuál no tiene sección propia?

**Qué observar:** el estándar describe un contrato como un archivo de texto que una persona puede leer y un programa puede comprobar. Fíjate en qué parte pide el nombre del equipo responsable y en cuántas partes hablan de calidad y de servicio: son las promesas que más discusiones evitan. Si la página cambió desde esta redacción, manda la página.

## Transformar: limpiar, enriquecer, agregar, anonimizar y derivar

**Transformar** es cambiar la forma o el contenido de un dato para que sirva a otro uso. Casi siempre se hace por programa (el recorrido técnico, con sus herramientas, está en el curso de [Ingeniería de datos](https://aaramirez.github.io/ingenieria-de-datos/04-etl-y-elt.html)), pero la decisión de qué transformar es del negocio. Hay cinco clases:

1. **Limpiar** (*cleansing*): corregir lo que está mal escrito o repetido. «Nrte» pasa a «Norte». Riesgo: perder el valor original; la buena práctica es **añadir una columna limpia y dejar la original**.
2. **Enriquecer** (*enrichment*): agregar información de otra fuente. A partir de la ciudad se añade la región con una tabla de referencia. Riesgo: que esa tabla esté mal o desactualizada.
3. **Agregar** (*aggregation*): resumir muchos registros en pocos. Los 83.300 pedidos de noviembre se vuelven unos 2.780 al día. Riesgo: esconder los extremos (un día de 9.000 pedidos desaparece en el promedio) y no poder volver al detalle.
4. **Anonimizar** (*anonymization*) o **seudonimizar** (*pseudonymization*): quitar o reemplazar lo que identifica a una persona. Cambiar el nombre por un código es seudonimizar; si alguien conserva la tabla de equivalencias, la persona sigue siendo identificable. Riesgo: creer que un dato está anonimizado cuando se puede reidentificar. Cómo hacerlo de verdad está en [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/13-anonimizar-de-verdad.html).
5. **Derivar** (*derivation*): calcular un dato nuevo a partir de otros. «Cliente activo» no existe en ningún formulario: se deriva de las facturas. Riesgo: cambiar la definición sin avisar, que es exactamente lo que le pasó a la cifra de Comercial.

*Diagrama: **Cinco transformaciones.** Cinco tarjetas: limpiar («Nrte» pasa a «Norte»), enriquecer (se añade la región a partir de la ciudad), agregar (83.300 pedidos de noviembre pasan a unos 2.780 al día), anonimizar (el nombre pasa a un código) y derivar (de facturas a «cliente activo»). Cada una trae su riesgo principal, y una banda inferior recuerda que cada transformación deja su ficha: qué se hizo, con qué regla, quién y cuándo.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/04-usar-y-transformar.html#04-diagrama-4))

Una transformación es a la vez un riesgo y una oportunidad. Es una oportunidad porque un dato bien limpio y bien derivado vale más que el crudo. Es un riesgo porque cada una es una decisión de significado. La disciplina que pide el gobierno del dato no es transformar menos sino **transformar con ficha**: una línea que diga qué, con qué regla, quién y cuándo, guardada junto al resultado.

*Esta sección tiene código; si no programas, lee el primer párrafo de la práctica y salta al laboratorio.*

### Práctica (en la terminal): Mira una transformación pendiente: las regiones mal escritas

Con la tabla de 200 clientes de ejemplo (el capítulo [1](https://aaramirez.github.io/ciclo-de-vida-del-dato/01-el-dato-como-activo.html) explica cómo descargar el proyecto `cvd-ejemplo`, y su `README.md` manda si algo difiere), vas a perfilar la columna `region` para ver qué haría falta limpiar. Desde la carpeta `cvd-ejemplo`:

```
# Windows (PowerShell)
python -m cvd perfil clientes-ejemplo.csv

# macOS y Linux
python3 -m cvd perfil clientes-ejemplo.csv
```

1. En la salida, busca la fila de `region` y lee la columna «distintos».
2. Abre `datos/clientes-ejemplo.csv` en una hoja de cálculo y filtra la columna `region`: anota los valores que aparecen.
3. Decide qué transformación aplicarías y dónde dejarías la ficha.

La salida (recortada a las líneas que importan) es esta:

```
Archivo: clientes-ejemplo.csv   Registros: 200   Columnas: 17
Sistemas de origen: CRM 78, ERP 102, POS 10, WEB 10

columna         vacíos  % vacíos  distintos  valor más común               veces
ciudad          0       0,0 %     6          Altamira                      37
region          0       0,0 %     7          Centro                        67
segmento        0       0,0 %     5          Tienda de barrio              114
```

**Qué observar:** `region` tiene 7 valores distintos, aunque la empresa solo tiene tres regiones (Norte, Centro y Sur): los otros cuatro son «centro», «norte», «sur» y «Nrte», escritos distinto. Si cuentas clientes por región sin limpiar, «centro» y «Centro» salen como dos regiones. Eso es una transformación de **limpiar**: se corrige añadiendo una columna nueva (por ejemplo, `region_limpia`) y se deja la original intacta, con una nota que diga qué regla se aplicó. El archivo es una muestra con más problemas a propósito: no extrapoles sus porcentajes a la empresa.

## El problema de las copias: extracciones a hojas de cálculo, informes por correo y versiones que se contradicen

Cada vez que alguien baja datos a una hoja, pega una tabla en un correo o exporta un informe, crea una **copia**. La copia es útil: es rápida y no necesita permiso de nadie. Pero una copia envejece sola. La fuente sigue cambiando cada día y la copia se queda con la foto del día que se sacó, y si nadie anotó la fecha, parece tan oficial como la fuente.

En Alimentos Ejemplo hay un ejemplo clásico: la hoja `clientes_vip_final_v3.xlsx` del área comercial, la **hoja de cálculo paralela** que se armó hace dos años exportando clientes del CRM, se fue completando a mano con columnas propias y se reenvía por correo cada mes. Hay un `v2` y probablemente un «final_final» en algún escritorio. Nadie sabe de qué fecha es su última carga, qué filtro se le aplicó ni quién la editó por última vez. Esa hoja es una de las causas de que las cifras de clientes no coincidan, y volverá en el capítulo [5](https://aaramirez.github.io/ciclo-de-vida-del-dato/05-archivo-retencion-eliminacion.html), porque es donde un dato borrado «sigue estando».

*Diagrama: **El problema de las copias.** En el centro, la fuente: el ERP con 200.000 clientes activos al corte del 30-11-2026. Alrededor, cuatro copias: la hoja `clientes_vip_final_v3.xlsx`, un informe en PDF enviado por correo, una extracción para una campaña (las tres con flechas punteadas, porque envejecen solas) y la copia del almacén de datos, que sí tiene carga nocturna y rastro y se marca como la copia buena.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/04-usar-y-transformar.html#04-diagrama-5))

No se resuelve prohibiendo copiar, porque la gente copiará de todos modos. Se resuelve haciendo más fácil lo correcto que lo incorrecto:

- **Una fuente publicada.** Un solo lugar (la vista `dw.v_clientes_activos`, un tablero) donde está la cifra vigente. Quien la necesita la consulta ahí.
- **Copias con fecha y caducidad.** Toda extracción lleva en el nombre y en la primera fila de dónde y de cuándo es, y se borra cuando termina su propósito.
- **Un inventario de copias.** Si se sabe dónde están, se pueden borrar cuando toca (capítulo [5](https://aaramirez.github.io/ciclo-de-vida-del-dato/05-archivo-retencion-eliminacion.html)) y se pueden gobernar. La hoja paralela, como almacén sin gobierno, se trata en el capítulo [3](https://aaramirez.github.io/ciclo-de-vida-del-dato/03-capturar-y-almacenar.html).
- **Copias con rastro.** Cuando se copia a un sistema nuevo, se registra en el catálogo y en el linaje. Herramientas abiertas como **OpenLineage**, un estándar que recoge el linaje de los datos, existen justo para eso.

## Usos secundarios: el dato que se usa para algo distinto de aquello para lo que se capturó

Un **uso secundario** (*secondary use*) es el que se le da a un dato para algo distinto de aquello para lo que se capturó. El correo de un cliente se pidió para enviarle sus facturas; usarlo para una campaña de mercadeo es otra finalidad. No es por fuerza ilegal ni malo, pero sí obliga a preguntarse si es compatible con lo que el cliente esperaba.

**Andrea Salas**, coordinadora de mercadeo, no trabaja en tecnología; es usuaria de datos. Necesita los correos de los clientes de la región Norte para lanzar una promoción de salsas. Se los pide a Gabriela. La respuesta correcta no es «sí» ni «no», sino una secuencia de tres preguntas:

1. **¿Es compatible con aquello para lo que se capturó?** El correo se pidió para enviar facturas. Si la campaña no estaba prevista, puede hacer falta una base legal nueva, por ejemplo el consentimiento del cliente. Cómo lo exige cada ley es tema del área jurídica y de [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/09-principios-de-la-proteccion-de-datos.html).
2. **¿Lo aprueba la dueña del dominio?** El correo de un cliente es del dominio **cliente**, cuya dueña es **Marcela Bustos**. Sin su aprobación, no sale.
3. **¿Se entrega solo lo necesario?** Andrea necesita correos de la región Norte, no el número fiscal ni el límite de crédito. Se entregan las columnas mínimas y con una fecha de borrado.

*Diagrama: **Un uso secundario, paso a paso.** Andrea pide los correos para una campaña. Tres preguntas en cadena: ¿es compatible con aquello para lo que se capturó? (si no, primero se pide el consentimiento), ¿lo aprueba la dueña del dominio cliente, Marcela? (si no, no se comparte) y ¿se entrega solo lo necesario? (si no, se ajusta el pedido). Solo si las tres respuestas son sí, el resultado es «se comparte con condiciones».* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/04-usar-y-transformar.html#04-diagrama-6))

El laboratorio anterior contiene este caso: elige «Correo y teléfono de los clientes», destino «otra área» y propósito «analizar o hacer una campaña», y verás que el resultado es «necesita aprobación». No es un freno: es la manera de que Andrea tenga sus correos y de que Alimentos Ejemplo pueda explicar después por qué los tenía.

## Autoservicio de datos y IA: más gente usa más datos, con más preguntas de gobierno

Hasta hace unos años, pedir un dato era pedir un favor al área de tecnología (TI): llegaba una extracción y un informe. Hoy el **autoservicio de datos** (*self-service analytics*) permite que alguien como Tomás, o la propia Andrea, arme su tablero o su consulta sin intermediario, con herramientas de inteligencia de negocios y catálogos donde se busca qué hay. Es una excelente noticia para la agilidad y un reto para el gobierno: más personas, con más acceso, hacen más copias, más transformaciones y más usos secundarios, y cada una abre las preguntas de este capítulo.

La **inteligencia artificial** (*artificial intelligence*, IA) las multiplica. Un asistente al que se le puede preguntar en lenguaje natural «¿cuántos clientes activos tenemos?» responderá lo que encuentre, y si hay dos cifras, o dos definiciones, elegirá una sin que nadie lo vea. Para que responda bien hace falta lo mismo que para una persona, pero mejor escrito: una **definición** en el **glosario de negocio** (*business glossary*, la lista de los términos del negocio con su significado oficial), un **linaje** que diga de dónde sale la cifra, un **contrato de datos** que diga qué se promete y un **control de acceso** que diga qué puede leer cada usuario, también el asistente. Cómo se conectan los datos a un asistente (contexto, bases de conocimiento y permisos) es tema de [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/) y de los capítulos [15](https://aaramirez.github.io/ciclo-de-vida-del-dato/15-datos-para-ia.html) y [16](https://aaramirez.github.io/ciclo-de-vida-del-dato/16-tecnologia-del-gobierno.html) de este curso.

> **En la práctica.** Los sistemas donde vive todo esto existen y son públicos. Para **linaje**, el proyecto abierto **OpenLineage** define un formato común para que los orquestadores y los motores de consulta informen qué datos leyeron y escribieron; los catálogos abiertos **DataHub** y **OpenMetadata** lo muestran como un mapa de tablas y columnas, y hay catálogos comerciales (Collibra, Alation, Atlan, Microsoft Purview) que hacen lo mismo. Para **contratos de datos**, el estándar abierto ODCS describe el contrato y las herramientas de calidad (como Great Expectations, capítulo [10](https://aaramirez.github.io/ciclo-de-vida-del-dato/10-medir-la-calidad.html)) pueden comprobar sus reglas. Todos aparecen aquí como ejemplos públicos del mercado, no como recomendación.

La idea clave: **Cada transformación y cada copia deben dejar rastro: un dato que viaja sin su historia pierde su significado.**

### Pruébate

- **¿Por qué cambió de significado la cifra de «clientes activos» entre Finanzas y Comercial si nadie la falsificó?**
  Respuesta: Porque en varios pasos se usó otra regla (el estado «activo» del CRM en vez de «una factura en 12 meses») y no se unificaron duplicados, y ninguno de esos cambios quedó anotado. Son 12.600 clientes sin compras en un año más 18.900 registros duplicados: 31.500 de diferencia.
- **¿Qué se exige más a medida que un dato se comparte más lejos del dueño?**
  Respuesta: Más condiciones: contrato y finalidad con terceros, obligación legal y registro con los reguladores. Y hay menos control, porque lo que sale de la empresa solo se puede exigir si quedó escrito.
- **¿Qué seis partes tiene el contrato de datos de «clientes activos» del capítulo?**
  Respuesta: Qué significa, estructura, calidad prometida, servicio (SLA), equipo responsable y reglas de cambio.
- **Andrea quiere los correos de los clientes para una campaña. ¿Qué tres preguntas se hacen antes de dárselos?**
  Respuesta: Si es compatible con aquello para lo que se capturó, si lo aprueba la dueña del dominio (Marcela) y si se entrega solo lo necesario, con fecha de borrado.
- **¿Por qué es buena práctica limpiar «Nrte» en una columna nueva y no sobre la original?**
  Respuesta: Porque así no se pierde el valor original, se puede revisar la regla y se puede volver atrás si la regla estaba mal.
- **¿Qué diferencia hay entre seudonimizar y anonimizar?**
  Respuesta: Seudonimizar reemplaza lo que identifica por un código, pero quien tenga la tabla de equivalencias puede volver a identificar a la persona; anonimizar de verdad impide reidentificarla.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué diferencia hay entre una licencia Creative Commons «BY» y una «BY-SA»?
   Pista: busca «Creative Commons licencias BY BY-SA».
2. En el versionado semántico (*semantic versioning*), ¿qué significa cada uno de los tres números de una versión como 3.2.0 y cuándo sube el primero?
   Pista: busca «semantic versioning MAJOR MINOR PATCH».
3. ¿Qué diferencia hay entre ETL y ELT?
   Pista: busca «ETL vs ELT».
4. ¿Qué es el k-anonimato y por qué no basta quitar el nombre de una tabla?
   Pista: busca «k-anonymity re-identification».

### Para saber más

- [Open Data Contract Standard (ODCS), documentación oficial](https://bitol-io.github.io/open-data-contract-standard/latest/home) · referencia
- [OpenLineage: el estándar abierto de linaje (inglés)](https://openlineage.io/) · referencia
- [DataHub: guía de linaje (inglés)](https://docs.datahub.com/docs/features/feature-guides/lineage) · referencia
- [Creative Commons: las licencias (inglés)](https://creativecommons.org/share-your-work/cclicenses/) · referencia
- [Ingeniería de datos: ETL y ELT](https://aaramirez.github.io/ingenieria-de-datos/04-etl-y-elt.html) · lectura

---

# Archivo, retención y eliminación segura: el final del ciclo

*Un cliente de Alimentos Ejemplo pide que se borren sus datos, y Gabriela Ferreyra descubre que nadie sabe cuántos lugares guardan una copia: el ERP, el CRM, las réplicas, las copias de seguridad, el almacén de datos, los informes y una hoja de cálculo que no figura en ningún inventario. Este capítulo explica cuánto tiempo se guarda cada cosa, cuándo pasa a un archivo, cómo se destruye sin dejar rastro y qué se hace cuando el cliente pide borrar lo que la ley manda guardar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ciclo-de-vida-del-dato/05-archivo-retencion-eliminacion.html.

**Gabriela Ferreyra**, jefa de datos y gobierno del dato de **Alimentos Ejemplo** (empresa ficticia, con datos sintéticos), recibe un correo del área jurídica: «Tienda Don José» pidió por escrito que se borren sus datos. Parece una tarea de diez minutos. Un día después, Ricardo Sandoval, el jefe de tecnología (TI, *Information Technology*, tecnologías de la información), le cuenta que borró la ficha del **ERP** (*Enterprise Resource Planning*, planificación de recursos empresariales) y del **CRM** (*Customer Relationship Management*, gestión de la relación con clientes). Gabriela hace una pregunta sencilla: «¿Y las copias de seguridad, el almacén, los informes y la hoja de los clientes importantes?». Nadie sabe contestar. Este capítulo es el final del ciclo: las etapas de **archivo**, **retención** y **eliminación**, la quinta, la sexta y la séptima de las siete del capítulo [2](https://aaramirez.github.io/ciclo-de-vida-del-dato/02-etapas-del-ciclo.html). Es la que más se olvida, porque nadie se queja el día que un dato sobra, y se paga el día en que llega una filtración, una auditoría o un litigio.

## El trastero de la casa: guardar todo es caro y peligroso, no guardar nada es ilegal

> **Imagínalo así.** El trastero de la casa. Si guardas todo «por si acaso», el trastero se llena, no encuentras nada, pagas el espacio y, si hay una inundación o un robo, pierdes cosas que ni recordabas. Si tiras todo cada año, un día necesitarás la garantía de la nevera y no estará. Lo sensato es una regla escrita: las garantías, mientras dure la garantía; las facturas, mientras las pida la autoridad; los apuntes del colegio, hasta que se acaben las clases. Y un día al año, sacar lo vencido.

Con los datos pasa igual, con tres diferencias. Los datos no pesan ni se ven, así que nadie nota que el trastero está lleno. Algunos tienen **datos personales** (*personal data*: los que identifican a una persona, como su nombre, su documento o su correo), y cada año de más es un año más de exposición. Y hay datos que la ley o un litigio obligan a conservar. De ahí tres palabras que se confunden y conviene separar:

- **Archivo** (*archive*): el lugar y la forma en que se guardan los datos que ya no se usan a diario pero se deben poder encontrar.
- **Retención** (*retention*): el tiempo que debe conservarse un dato, y la regla que lo dice.
- **Eliminación segura** (*secure deletion*): destruir el dato de modo que no se pueda recuperar, incluidas todas sus copias.

El archivo es un **dónde**, la retención es un **cuánto tiempo** y la eliminación es un **cómo y cuándo**. Este curso no repite el recorrido técnico de plataformas, del almacenamiento **caliente** (*hot*: el de uso diario, rápido y caro), **tibio** (*warm*: el de consulta ocasional) y **frío** (*cold*: el de archivo, barato y lento), ni del borrado en un **lakehouse** (*lakehouse*: una plataforma que junta en un solo lugar los archivos de un lago de datos y las tablas de un almacén de datos): eso está en [Ingeniería de datos](https://aaramirez.github.io/ingenieria-de-datos/11-retencion-archivo-y-borrado.html). Aquí se ve la decisión de negocio y de gobierno: quién fija los plazos, qué se borra, cómo se comprueba.

*Diagrama: **El tramo final de la vida de un dato.** Arriba, las siete etapas del ciclo con tres resaltadas (archivo, retención y eliminación). Debajo, cuatro barras en el tiempo: el uso diario, que termina primero; el archivo, desde que el dato deja de usarse a diario hasta que vence el plazo; la retención, cuyo plazo cuenta desde la fecha de referencia (la emisión de la factura, la última compra) hasta la eliminación; y la retención por litigio, que se prolonga más allá del plazo y suspende el borrado. Al vencer el plazo, si no hay litigio, llega la eliminación segura.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/05-archivo-retencion-eliminacion.html#05-diagrama-1))

## Archivo: datos que ya no se usan a diario pero se deben poder encontrar

Un dato envejece. La factura de ayer se consulta todos los días; la de hace cuatro años, una vez al año, cuando llega una auditoría. Mantener las dos en la misma base operativa vuelve más lento el sistema y encarece el almacenamiento. El **archivo** es mover lo viejo a un lugar más barato y más lento, sin perderlo.

Archivar bien exige tres cosas que casi siempre se olvidan. Primera: **poder encontrarlo**. Un archivo sin índice es un trastero sin etiquetas; cada dato archivado debe llevar sus **metadatos** (*metadata*, los datos sobre el dato: qué es, de cuándo, de quién y qué plazo tiene). Segunda: **poder leerlo**. Un archivo guardado en el formato de un programa que ya no existe se conserva, pero no se lee; por eso se archiva en formatos abiertos y documentados. Tercera: **seguir siendo gobernado**. Lo archivado sigue teniendo dueño, sigue clasificado y sigue sujeto a su plazo: archivar no es esconder.

Los sistemas donde ocurre esto son los que ya conoces. El ERP y las bases operativas pasan los registros viejos a tablas o almacenes de menor costo; los proveedores de nube ofrecen **reglas de ciclo de vida** para que los archivos pasen solos a un almacenamiento más barato y, al vencer, se eliminen (por ejemplo, las de [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html), [Azure Blob](https://learn.microsoft.com/en-us/azure/storage/blobs/lifecycle-management-overview) y [Google Cloud Storage](https://cloud.google.com/storage/docs/lifecycle)). Se mencionan como ejemplos públicos del mercado.

## Retención: calendario de conservación, plazos legales, plazos de negocio y retención por litigio (*legal hold*)

La **retención** se decide en un **calendario de retención** (*retention schedule*): una tabla que dice, para cada tipo de dato, cuánto tiempo se conserva, quién es el área dueña y desde cuándo se cuenta el plazo. Cada fila sale de dos fuerzas:

- **El plazo legal.** Las leyes tributarias, laborales y de protección de datos obligan a guardar ciertas cosas un mínimo de tiempo (una factura, la nómina), y a **no** guardar otras más de lo necesario (los datos personales). Los plazos varían por país y se confirman con el área jurídica: **los de este curso son ilustrativos**.
- **El plazo de negocio.** Aunque la ley no obligue, el negocio puede necesitar un dato un tiempo: los pedidos de los últimos cinco años sirven para analizar ventas, las lecturas de un sensor sirven para investigar un reclamo de calidad.

Se guarda lo que pida el más largo de los dos y se borra al vencer, salvo que haya una **retención por litigio** (*legal hold*): una orden del área jurídica que suspende el borrado de ciertos datos porque hay, o se prevé, un proceso legal, una investigación o una auditoría. Mientras dura, **no se borra nada de lo que cubre**, aunque el plazo haya vencido, y sale cuando jurídico lo levanta.

*Diagrama: **Calendario de retención ilustrativo de Alimentos Ejemplo.** Ocho barras horizontales, una por tipo de dato, con sus años y el área dueña: factura, contrato de cliente y nómina, 10 años; pedido, 5; ficha de cliente inactivo, 3; lectura de sensor de planta, 2; grabación de llamada y currículo no seleccionado, 1. Son los plazos del archivo `plazos-ejemplo.csv`, ilustrativos: los reales los confirma el área jurídica.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/05-archivo-retencion-eliminacion.html#05-diagrama-2))

Que cada tipo de dato tenga **un área dueña del plazo** es lo que lo hace cumplible: Finanzas responde por el plazo de las facturas, Personas por el de los currículos, Atención por el de las grabaciones. El **comité de gobierno** aprueba el calendario y la oficina de gobierno lo mantiene (los roles, en el capítulo [7](https://aaramirez.github.io/ciclo-de-vida-del-dato/07-roles-y-politicas.html)). El plazo se cuenta desde una **fecha de referencia** que depende del tipo: la emisión de una factura, la última compra de un cliente, el fin de un contrato. Y la clasificación del capítulo [13](https://aaramirez.github.io/ciclo-de-vida-del-dato/13-seguridad-y-cumplimiento.html) influye: un dato personal es al menos Confidencial, y guardarlo de más pesa más.

El primer laboratorio te deja decidir los plazos de doce tipos de dato y ver el costo de acertar o equivocarte.

> **Laboratorio interactivo: Calendario de retención**
>
> Asigna un plazo de conservación a doce tipos de dato de Alimentos Ejemplo (facturas, nómina, currículos, grabaciones de llamadas, lecturas de sensores y otros). El laboratorio calcula cuántos terabytes se acumulan a diez años, cuántos sobran respecto a lo necesario, cuántos tipos se borrarían antes de lo que exige la ley y cuántos datos personales se guardan de más, con un semáforo que siempre trae texto. Prueba los tres botones: el calendario del curso, guardar todo para siempre y todo a un año.
>
> Todo es ilustrativo y sintético: los plazos de los ocho primeros tipos son los de `plazos-ejemplo.csv`; los cuatro últimos, los volúmenes en terabytes (TB) por año y los «mínimos legales» son supuestos del curso, no reglas. Los plazos reales de cada país los confirma el área jurídica. «Almacenado a 10 años» es lo que se acumula cuando el calendario lleva diez años funcionando.
>
> Se usa en la página: https://aaramirez.github.io/ciclo-de-vida-del-dato/05-archivo-retencion-eliminacion.html#05-lab-1

La práctica siguiente aplica el calendario a un inventario de 59 registros y decide uno por uno. El árbol de decisión que usa el programa es el de la figura:

*Diagrama: **La decisión sobre cada registro.** Primero: ¿está en retención por litigio? Si sí, se conserva aunque el plazo haya vencido. Si no: ¿el titular pidió suprimirlo? Si no lo pidió, se mira el plazo: vencido, se borra; vigente, se conserva. Si lo pidió, se mira el plazo: vencido, se borra; vigente, se pregunta si la ley obliga a guardarlo (factura, nómina o contrato): si obliga, se bloquea su uso; si no, se borra. Al pie, el resultado de la práctica: 28 a borrar, 30 a conservar y 1 a bloquear.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/05-archivo-retencion-eliminacion.html#05-diagrama-3))

*Esta sección tiene código; si no programas, lee el primer párrafo de la práctica y salta al laboratorio.*

### Práctica (en la terminal): Aplica el calendario de retención a un inventario

Con el proyecto `cvd-ejemplo` (el capítulo [1](https://aaramirez.github.io/ciclo-de-vida-del-dato/01-el-dato-como-activo.html) explica cómo descargarlo; su `README.md` manda si algo difiere), vas a correr el calendario de retención sobre 59 registros con fecha de corte 16-12-2026. Desde la carpeta `cvd-ejemplo`:

```
# Windows
python -m cvd retencion --calendario retencion-ejemplo.csv --hoy 2026-12-16

# macOS y Linux
python3 -m cvd retencion --calendario retencion-ejemplo.csv --hoy 2026-12-16
```

1. Lee la primera línea: cuántos registros hay y cuántos se borran, se conservan o se bloquean.
2. En la tabla por tipo, anota cuáles tienen más registros «a borrar».
3. En «Casos especiales», lee los tres registros y el motivo de cada decisión.
4. Agrega `--detalle` al final del comando para ver los 59 registros uno por uno.

La salida real es esta:

```
Inventario: 59 registros. Hoy: 2026-12-16. Plazos: plazos-ejemplo.csv (ilustrativos).
Borrar: 28   Conservar: 30   Bloquear: 1

tipo                       plazo (años)  registros  a borrar
-------------------------  ------------  ---------  --------
factura                    10            8          2       
contrato_cliente           10            8          0       
nomina                     10            6          1       
curriculo_no_seleccionado  1             9          8       
grabacion_llamada          1             8          8       
lectura_sensor_planta      2             6          3       
pedido                     5             8          3       
ficha_cliente_inactivo     3             6          3       

Casos especiales:
id    tipo                    fecha       decisión   motivo                                                                              
----  ----------------------  ----------  ---------  ------------------------------------------------------------------------------------
D016  ficha_cliente_inactivo  2021-06-20  borrar     supresión pedida y plazo vencido                                                    
D026  factura                 2014-03-31  conservar  retención por litigio (legal hold): no se borra aunque venció                       
D028  factura                 2023-05-10  bloquear   supresión pedida, pero la ley obliga a guardarlo hasta 2033-05-10: se bloquea su uso
```

**Qué observar:** 28 se borran, 30 se conservan y 1 se bloquea. Los tipos de plazo corto (currículos y grabaciones, 1 año) concentran casi todo lo que vence: de 9 currículos se borran 8, y de 8 grabaciones, las 8. Los de plazo largo casi no vencen. Los tres casos especiales muestran el orden de las reglas: D026 es una factura de 2014, de plazo vencido, y aun así se **conserva** por el litigio; D016 es una ficha de cliente inactivo con el cliente pidiendo su supresión y el plazo vencido: se **borra**; D028 es una factura de 2023 con el cliente pidiendo la supresión, pero la ley obliga a guardarla hasta 2033-05-10 (plazo ilustrativo): no se borra, se **bloquea su uso**. El archivo es una muestra preparada a propósito; no extrapoles sus porcentajes a la empresa.

*Diagrama: **Los tres casos especiales de la práctica.** Tres columnas con su código, sus datos y su resultado. D016, ficha de cliente inactivo: última compra el 2021-06-20, plazo de 3 años vencido el 2024-06-20, el cliente pidió suprimirla: se borra. D026, factura de 2014: plazo de 10 años vencido el 2024-03-31, pero hay retención por litigio: se conserva. D028, factura de 2023: plazo hasta el 2033-05-10 (ilustrativo), el cliente pidió suprimirla y la ley obliga a guardarla: se bloquea su uso.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/05-archivo-retencion-eliminacion.html#05-diagrama-6))

## Eliminación, anonimización y destrucción segura: borrar un archivo no es destruir el dato

Cuando un plazo vence y no hay litigio, el dato se elimina. Pero «borrar» tiene niveles. En un computador, «eliminar» un archivo casi siempre quita solo la referencia que dice dónde está; los datos siguen en el disco hasta que algo escriba encima. Es como arrancar de la agenda la hoja del índice: las páginas siguen ahí. Por eso se habla de **eliminación segura**: la que hace infactible recuperar el dato.

La guía más usada para esto es la **NIST SP 800-88** (**NIST**, *National Institute of Standards and Technology*, Instituto Nacional de Estándares y Tecnología de Estados Unidos; **SP**, *Special Publication*, publicación especial), titulada *Guidelines for Media Sanitization* (guía para la sanitización de medios). **Sanitizar** (*sanitize*) un medio es hacer que el acceso a los datos que contiene sea infactible con el nivel de esfuerzo elegido. A diciembre de 2026, la edición vigente es la **Revisión 2, publicada en septiembre de 2025**, que reemplazó a la Revisión 1 de 2014; la guía no tiene fuerza de ley fuera de las agencias federales de EE. UU., pero se usa como referencia en todo el mundo. Distingue tres métodos:

- **Clear** (limpiar): sobrescribir lo que el usuario puede direccionar con las órdenes normales de lectura y escritura. La Revisión 2 aclara que **no hacen falta varias pasadas**: la vieja receta de sobrescribir muchas veces con patrones es obsoleta, y en medios modernos (como los **SSD**, *Solid State Drive*, discos de estado sólido, con celdas de reserva) puede dejar restos. Si se puede, se prefiere Purge.
- **Purge** (purgar): técnicas físicas o lógicas que hacen infactible recuperar el dato incluso con técnicas de laboratorio, y dejan el medio reutilizable. Entre las lógicas están sobrescribir con órdenes dedicadas del dispositivo, el borrado por bloques y el **borrado criptográfico** (*cryptographic erase*); para las técnicas aceptables según el tipo de medio, la guía remite a una norma del Instituto de Ingenieros Eléctricos y Electrónicos (*Institute of Electrical and Electronics Engineers*, IEEE), la IEEE 2883.
- **Destroy** (destruir): destruir físicamente el medio (triturar, pulverizar, incinerar, fundir o desintegrar) para que ya no sirva. Es lo adecuado para papel y para medios dañados o fuera de uso.

*Diagrama: **Los tres métodos de NIST SP 800-88 Rev. 2.** Tres tarjetas, de menos a más garantía: Clear (sobrescribir con las órdenes normales; no hacen falta varias pasadas), Purge (técnicas que hacen infactible recuperar el dato, con el medio reutilizable) y Destroy (destruir el medio). Debajo, una banda verde para el borrado criptográfico, que destruye las llaves de cifrado en vez de los datos, y otra con el certificado de sanitización que documenta lo hecho.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/05-archivo-retencion-eliminacion.html#05-diagrama-4))

El **borrado criptográfico** merece una explicación aparte porque es lo que hace posible borrar en la nube. Si los datos están cifrados, destruir **la llave** deja ilegible todo lo cifrado con ella, sin tocar un solo disco. Es rápido y, según la guía, en el almacenamiento lógico o virtual (como la nube), donde el cliente no puede acceder al disco físico, puede ser **la única técnica de purga viable**. El cifrado es tema de [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/03-que-es-cifrar.html); aquí basta la idea: cifrar bien desde el principio hace más fácil el final.

Hay una cuarta salida, que no es destruir: la **anonimización** (*anonymization*). Si un dato personal se transforma de modo que ya no identifique a nadie, deja de ser un dato personal y se puede conservar para estadísticas. Pero anonimizar de verdad es difícil (cambiar un nombre por un código es solo **seudonimizar**, *pseudonymize*: con una tabla aparte se puede volver a la persona), y por eso no se usa para esquivar un borrado; se explica en [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/13-anonimizar-de-verdad.html).

## Borrar en cascada: copias de seguridad, réplicas, informes y hojas de cálculo con el mismo dato

El problema real del correo de Gabriela no es borrar un registro: es que el mismo dato vive en muchos sitios. El capítulo [4](https://aaramirez.github.io/ciclo-de-vida-del-dato/04-usar-y-transformar.html) mostró cómo se multiplican las copias; aquí aparece la factura. Cuando un cliente pide borrar sus datos, hay que seguirlos por todo el recorrido:

- El **ERP** y el **CRM**, los sistemas de origen: lo más evidente.
- La **réplica** de la base en otra sede: suele copiar el borrado del origen casi enseguida, pero hay que comprobarlo.
- Las **copias de seguridad** (capítulo [3](https://aaramirez.github.io/ciclo-de-vida-del-dato/03-capturar-y-almacenar.html): copia completa diaria a las 02:00 y réplica a otra sede). Una copia **no se edita**: no se quita un cliente de una foto tomada ayer. En la práctica, el dato sale cuando la copia vence en su rotación, y hay que dejar anotada la lista de borrados, para volver a aplicarla si algún día se restaura.
- El **almacén de datos** (`dw.dim_cliente`), que se borra o se anonimiza en la siguiente carga nocturna.
- Los **informes y tableros** con extractos del cliente, que se regeneran sin él.
- La **hoja de cálculo paralela** `clientes_vip_final_v3.xlsx` y todas las demás copias manuales: no hay sistema que las borre, alguien debe encontrarlas. Son la causa más común de que un dato «borrado» siga existiendo.
- Los **modelos** de analítica o de inteligencia artificial (IA, *Artificial Intelligence*) entrenados con ese dato (el [capítulo 15](https://aaramirez.github.io/ciclo-de-vida-del-dato/15-datos-para-ia.html) trata cuándo y cómo un dato debe salir de un modelo).

*Diagrama: **El borrado en cascada, paso a paso.** Cuatro participantes arriba y el tiempo corriendo hacia abajo. ① El titular, «Tienda Don José», pide por escrito que se borren sus datos. ② La oficina de gobierno registra la solicitud con fecha, quién la recibió y qué se decidió. ③ Manda la orden a los sistemas en línea: en el CRM, la réplica y el almacén de datos se borra; en el ERP se bloquea lo que la ley obliga a guardar. ④ Recorre el resto de los lugares: las copias de seguridad se borran al vencer su rotación, los informes se regeneran, el modelo «Riesgo de abandono» se trata en el capítulo 15 y la hoja paralela se busca y se borra a mano. ⑤ y ⑥ Los sistemas y el resto confirman lo borrado y lo que queda en espera. ⑦ La oficina guarda la evidencia: un registro de borrado. ⑧ Responde al titular qué se borró, qué se bloqueó y por qué. Las flechas continuas son órdenes; las punteadas, confirmaciones.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/05-archivo-retencion-eliminacion.html#05-diagrama-5))

Lo que hace posible la cascada no es una herramienta sino un **inventario**: saber dónde está cada dato. Ahí entran el catálogo y el linaje (capítulo [12](https://aaramirez.github.io/ciclo-de-vida-del-dato/12-metadatos-catalogo-linaje.html)): el linaje de «clientes activos» del capítulo anterior sirve para saber en qué tablas y en cuántos informes está el cliente. Sin inventario, la orden de borrado se cumple a ciegas.

> **Laboratorio interactivo: ¿Dónde sigue estando?**
>
> Un cliente pide borrar sus datos. Elige el caso (una ficha inactiva, una factura de 2023 que la ley obliga a guardar o una factura en litigio) y marca en qué lugares incluyes la orden de borrado: ERP, CRM, réplica, copias de seguridad, almacén, informes, hoja paralela y modelo. Cada lugar se pinta según el resultado (borrado, en espera, guardado por ley o litigio, o resto sin decidir) y la lectura te dice cuántos restos quedan. Prueba «Solo el ERP y el CRM (lo habitual)» y compara con «Todo el recorrido».
>
> El cliente es «Tienda Don José» de Alimentos Ejemplo (empresa ficticia, datos sintéticos). Marca los lugares que incluyes en la orden de borrado. Las fechas de los casos son las de la práctica `retencion --calendario retencion-ejemplo.csv --hoy 2026-12-16`. Los plazos legales reales los confirma el área jurídica.
>
> Se usa en la página: https://aaramirez.github.io/ciclo-de-vida-del-dato/05-archivo-retencion-eliminacion.html#05-lab-2

## Derecho de supresión y retención: qué hacer cuando un cliente pide borrar lo que la ley manda guardar

Casi todas las leyes de datos personales dan a las personas el **derecho de supresión** (*right to erasure*) o cancelación: pedir que se borren sus datos cuando ya no hacen falta, o cuando retiran su consentimiento. Y casi todas dicen que ese derecho **no es absoluto**: no se aplica a lo que la ley obliga a conservar (una factura que la autoridad tributaria puede pedir) ni a lo necesario para defenderse en un proceso legal. Qué dice cada ley, con qué plazos de respuesta y excepciones, cambia por país y se confirma con el área jurídica; [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/10-tus-derechos.html) los recorre.

La figura de arriba lo resume en el orden de las reglas, el mismo que usa el programa de la práctica:

1. **El litigio manda sobre todo.** Si hay retención por litigio, nada se borra (D026).
2. **La ley manda sobre la supresión.** Si el cliente pide borrar algo que la ley obliga a guardar, no se borra: se **bloquea su uso** (D028). El dato queda guardado, pero nadie lo consulta para nada que no sea cumplir esa obligación, y se le dice al cliente, con claridad, qué se borró y qué no, y por qué.
3. **Si nada obliga a guardarlo, la supresión se cumple**, aunque el plazo no haya vencido (la ficha de un cliente que pide borrarse).
4. **Si el plazo venció, se borra**, lo haya pedido alguien o no (D016, o los currículos de más de un año).

Un detalle de método: la **supresión pedida** es un evento que se registra con su fecha. La respuesta al cliente tiene plazos legales que varían, y por eso la oficina de gobierno lleva un registro de solicitudes con quién las recibió, qué se decidió, qué se borró y qué no.

## Cómo se prueba que se borró: evidencia y certificados

Borrar sin dejar evidencia es casi tan malo como no borrar: el día de una auditoría o de un reclamo, «lo borramos» no basta. La evidencia es lo que demuestra que se hizo, con qué método y quién respondió.

La guía NIST SP 800-88 Rev. 2 pide completar, para cada medio sanitizado, un **certificado de sanitización** (*certificate of sanitization*) con al menos: fabricante, modelo y número de serie del medio, el método (clear, purge o destroy) y la técnica usada, la herramienta con su versión, el método de verificación y los datos de quien hizo y verificó, con fecha y lugar. Puede ser de papel o electrónico: un sistema que escanea el código de barras de cada disco y registra el borrado ya es un certificado. La Revisión 2 distingue además la **verificación** (comprobar que la técnica terminó bien, por ejemplo con el estado de la herramienta) de la **validación** (decidir si el dato quedó realmente fuera de alcance), y dice que, salvo que la política de la organización lo pida, no hace falta muestrear el contenido del medio después de un clear o un purge.

Para el borrado lógico en sistemas (no de discos) la evidencia equivalente es un **registro de borrado**: qué dato (por identificador, no por contenido), en qué sistema, cuándo, con qué orden y quién lo ejecutó, más la nota de lo que quedó en espera (las copias de seguridad que vencen después). Así, si alguien pregunta por Don José, hay una respuesta verificable.

> **En la práctica.** Las plataformas traen piezas para esto. El almacenamiento de objetos de **Amazon S3** ofrece *Object Lock*, que permite fijar un período de retención y también una **retención legal** (*legal hold*) sin fecha de vencimiento, que sigue protegiendo el objeto hasta que alguien autorizado la retira. **Microsoft Purview** (parte de Microsoft 365) tiene políticas y etiquetas de retención para conservar lo que hace falta y borrar lo que no. Los catálogos de datos y las herramientas de gobierno (capítulo [16](https://aaramirez.github.io/ciclo-de-vida-del-dato/16-tecnologia-del-gobierno.html)) registran la clasificación y el dueño que el calendario necesita. Son ejemplos públicos del mercado; ninguna reemplaza al calendario y a quien lo aprueba.

La idea clave: **Un dato que se conserva más de lo debido es un pasivo; uno que se borra antes de lo debido es una infracción: el calendario de retención decide los dos.**

### Pruébate

- **¿Qué diferencia hay entre archivo, retención y eliminación?**
  Respuesta: El archivo es dónde se guardan los datos que ya no se usan a diario; la retención es cuánto tiempo se conservan y la regla que lo dice; la eliminación es destruirlos de modo que no se puedan recuperar, copias incluidas.
- **Una factura de 2014 tiene el plazo vencido pero está en retención por litigio. ¿Se borra?**
  Respuesta: No. La retención por litigio (*legal hold*) manda sobre el plazo, y se conserva hasta que el área jurídica la levante (el caso D026).
- **Un cliente pide borrar una factura de 2023 que la ley obliga a guardar hasta 2033. ¿Qué se hace?**
  Respuesta: No se borra: se bloquea su uso hasta 2033-05-10 (plazo ilustrativo), se guarda solo para cumplir la obligación, y se le explica al cliente qué se borró y qué no (el caso D028).
- **¿Cuáles son los tres métodos de sanitización de NIST SP 800-88 y cuál es la edición vigente a diciembre de 2026?**
  Respuesta: Clear, Purge y Destroy. La vigente es la Revisión 2, publicada en septiembre de 2025, que reemplazó a la Revisión 1 de 2014.
- **¿Por qué no basta borrar el ERP y el CRM para atender una supresión?**
  Respuesta: Porque el dato sigue en la réplica, las copias de seguridad, el almacén, los informes, las hojas de cálculo paralelas y los modelos. Sin un inventario de dónde está, la orden de borrado se cumple a ciegas.
- **¿Qué es el borrado criptográfico y por qué sirve en la nube?**
  Respuesta: Es destruir las llaves con que se cifraron los datos, de modo que lo cifrado quede ilegible sin tocar el disco. En la nube, donde el cliente no accede al disco físico, puede ser la única técnica de purga posible.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el *wear leveling* de un SSD y cómo hace que sobrescribir un archivo no destruya siempre sus datos originales?
   Pista: busca «SSD wear leveling overprovisioning».
2. ¿Qué es la cadena de custodia (*chain of custody*) y por qué importa cuando se destruyen medios?
   Pista: busca «chain of custody media destruction».
3. ¿Quién publica la norma IEEE 2883 y qué técnicas de borrado cubre para cada tipo de medio?
   Pista: busca «IEEE 2883 sanitizing storage».
4. ¿Qué es la «regla 3-2-1» de las copias de seguridad y cómo choca con un borrado a pedido?
   Pista: busca «backup 3-2-1 rule».

### Para saber más

- [NIST SP 800-88 Rev. 2: Guidelines for Media Sanitization (inglés)](https://csrc.nist.gov/pubs/sp/800/88/r2/final) · referencia
- [Amazon S3: Object Lock (inglés)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html) · referencia
- [Microsoft Purview: políticas y etiquetas de retención (inglés)](https://learn.microsoft.com/en-us/purview/retention) · referencia
- [Ingeniería de datos: retención, archivo y borrado](https://aaramirez.github.io/ingenieria-de-datos/11-retencion-archivo-y-borrado.html) · lectura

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

---

# Roles, políticas y estándares: dueño, custodio, steward y comité

*Gabriela Ferreyra ya sabe que Finanzas y Comercial cuentan distinto a los clientes activos y que nadie puede decir quién tiene razón, porque nadie es el dueño de la palabra «cliente». Este capítulo reparte los papeles: quién decide, quién cuida el significado y la calidad, quién guarda los sistemas y quién se sienta en el comité. Después enseña a escribir los documentos que fijan las reglas, para que la gente los cumpla. Harás dos laboratorios: asignar los roles y redactar una política.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ciclo-de-vida-del-dato/07-roles-y-politicas.html.

**Gabriela Ferreyra**, jefa de datos y gobierno del dato de **Alimentos Ejemplo**, una empresa ficticia de alimentos envasados, tiene sobre su escritorio un problema que no es técnico. La directora financiera, **Valeria Saavedra**, presenta 200.000 clientes activos; la gerenta comercial, **Marcela Bustos**, presenta 231.500. Las dos tienen un motivo razonable. Cuando Gabriela pregunta «¿quién decide qué es un cliente activo?», se hace un silencio. Nadie lo decide, porque nadie lo tiene asignado. En el [capítulo 6](https://aaramirez.github.io/ciclo-de-vida-del-dato/06-dama-dmbok.html), con el DMBOK (*Data Management Body of Knowledge*) de DAMA (*Data Management Association*), viste que el gobierno del dato consiste en acordar quién decide qué sobre cada dato; aquí se pone nombre a cada papel.

Este capítulo es el dueño de los **roles**: los demás capítulos del curso los usan y remiten aquí. Una advertencia sobre la técnica: esta sección no tiene código y no hace falta ninguna formación técnica, porque el gobierno del dato se juega sobre todo en el organigrama y en el papel.

## El edificio de apartamentos: propietario, administrador y portero

En un edificio hay tres figuras que casi nadie confunde. El **propietario** decide qué se hace con su apartamento y responde por él. El **administrador** cuida las reglas de convivencia y el día a día: avisa, convoca, arregla. El **portero** guarda las llaves, abre la puerta y controla quién entra, pero no decide quién vive ahí.

> **Imagínalo así.** El edificio de apartamentos. En un edificio, el propietario decide, el administrador cuida y el portero guarda. Con los datos pasa lo mismo: el **dueño** decide, el ***data steward*** cuida el significado y la calidad, y el **custodio** guarda los sistemas y aplica los accesos. Si alguien intenta ser las tres cosas a la vez, o si una de las tres figuras falta, el edificio (y el dato) se descuida.

*Diagrama: **El edificio y los datos.** Tres filas con una flecha de doble punta. El propietario decide sobre su apartamento y es el dueño del dato, que decide el significado y el uso de su dominio. El administrador cuida las reglas y el día a día y es el *data steward*, que cuida el significado y la calidad. El portero guarda las llaves y controla quién entra y es el custodio, que guarda los sistemas y aplica los accesos que otros aprueban.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/07-roles-y-politicas.html#07-diagrama-1))

La analogía también muestra los errores típicos. Un portero que decide quién vive en el edificio es un custodio de tecnología que decide el significado de los datos de cliente, y eso pasa más de lo que parece, porque en muchas empresas el único que «tiene los datos» es el área de sistemas. Un edificio sin administrador es un conjunto de datos sin steward: nadie corrige lo que se rompe hasta que se rompe todo.

## Dueño del dato, custodio y data steward: quién hace qué

Los tres nombres, en el idioma que usa este curso, son estos.

El **dueño del dato** (*data owner*) es la persona del negocio que responde por un dominio y decide sobre él: quién puede usarlo, para qué, con qué definición y con qué nivel de calidad mínimo. Es una persona con autoridad y con cargo en el negocio, no en tecnología. No hace el trabajo diario: lo delega, pero la responsabilidad no se delega.

El **custodio** (*data custodian*) es quien guarda y protege los datos en los sistemas: los servidores, las bases, las copias de seguridad, los accesos. Ejecuta lo que el dueño decide. En Alimentos Ejemplo es **Ricardo Sandoval**, jefe de tecnología (TI, *Information Technology*, tecnologías de la información): custodia el ERP (*Enterprise Resource Planning*, planificación de recursos empresariales), el CRM (*Customer Relationship Management*, gestión de la relación con clientes), el almacén de datos y las copias de seguridad. Ricardo **no es dueño de ningún dominio**, y eso es deliberado: que quien guarda no decide qué significa.

El ***data steward*** (en este curso no se traduce; es el responsable del significado y la calidad del dato) trabaja con el dato todos los días. Escribe y mantiene las definiciones en el **glosario de negocio** (*business glossary*: la lista de términos con su definición aprobada), mide la calidad, atiende los casos raros y avisa al dueño cuando algo cambia. En Alimentos Ejemplo, **Diana Cuevas**, analista de datos maestros del equipo de Gabriela, es *steward* de cliente y de proveedor, y **Tomás Quintero**, analista de inteligencia de negocios, lo es de las cifras de ventas del tablero «Ventas · noviembre 2026».

Hay un detalle que confunde a los principiantes: **las palabras cambian de una fuente a otra**. La guía de roles de una universidad estadounidense y la política de una agencia pública colombiana de 2025 usan los mismos nombres con alcances distintos; esta última llama «custodio del dato» a lo que aquí es un *steward* (puedes verla en la práctica de esta sección). No es un error de nadie: no existe un diccionario universal. Lo importante es que **la empresa escriba su propio significado** y lo use siempre igual. Por eso este curso fija: dueño decide, *steward* cuida el significado y la calidad, custodio guarda y protege.

> **En la práctica.** Cada rol se escribe con nombre y apellido, no con cargo genérico: no «el área comercial», sino «Marcela Bustos». Cuando Marcela cambie de puesto, el rol se reasigna por escrito. En Alimentos Ejemplo, esos nombres viven en tres lugares: la política de gobierno, el campo «propietario» de cada conjunto de datos del **catálogo de datos** (*data catalog*: el inventario de qué datos hay y quién responde por ellos; capítulo 12) y la lista de integrantes del comité.

## Dominios de datos: cliente, producto, proveedor, empleado y finanzas, con su dueño

Un **dominio de datos** (*data domain*) es un grupo de datos que pertenecen a un mismo tema del negocio y tienen un mismo dueño: todo lo del cliente, todo lo del proveedor. Gobernar por dominios y no por sistema es una decisión clave: el cliente vive a la vez en el ERP, el CRM, el punto de venta y la tienda en línea, y si el dueño dependiera del sistema, habría cuatro dueños del mismo cliente.

| Dominio | Dueño | *Data steward* |
|---|---|---|
| Cliente | Marcela Bustos (comercial) | Diana Cuevas |
| Proveedor | Sebastián Prieto (compras) | Diana Cuevas |
| Producto | Federico Lagos (operaciones) | por designar |
| Empleado | Julieta Olmedo (personas) | por designar |
| Finanzas (con las cifras de ventas) | Valeria Saavedra (finanzas) | Tomás Quintero |

Los datos de cliente viven a la vez en el CRM, el ERP, el punto de venta y la tienda en línea; los de proveedor y empleado, en el ERP; los de producto, en el ERP y en los sensores de planta; los de finanzas, en el ERP, el almacén de datos y el tablero.

Esta tabla es la que le faltaba a Gabriela el día del silencio. Con ella, la definición de «cliente activo» tiene dueña (Marcela) y *steward* (Diana), y quien la aprueba es el comité. También muestra algo que debe incomodar: dos dominios todavía no tienen *steward* nombrado. En el [capítulo 8](https://aaramirez.github.io/ciclo-de-vida-del-dato/08-madurez-y-arranque.html) verás que eso cuenta como una brecha en la autoevaluación.

*Diagrama: **El organigrama del gobierno del dato de Alimentos Ejemplo.** Arriba, el comité de gobierno, que preside Valeria y se reúne una vez al mes; a su lado, la oficina de gobierno de tres personas que lidera Gabriela y que hace de secretaría técnica. En el medio, los cinco dueños de dominio, que se sientan en el comité. Abajo, los *stewards*: Diana (cliente y proveedor) y Tomás (cifras de ventas); producto y empleado, por designar. En la base, Ricardo como custodio de los sistemas, sin ser dueño de ningún dominio.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/07-roles-y-politicas.html#07-diagrama-2))

Ahora te toca a ti. En el primer laboratorio hay seis personas de la empresa y seis papeles. Algunas asignaciones parecen razonables hasta que se miran con cuidado: Ricardo como dueño del dominio cliente (porque «él tiene los datos»), Tomás como dueño (porque conoce las cifras) o Gabriela en todo (porque «ella es la de datos»). Pruébalas y lee qué conflicto aparece.

> **Laboratorio interactivo: Asigna los roles**
>
> Arrastra el nombre de una persona a cada papel, o elige en la lista de cada papel (sirve con teclado y en celular). El laboratorio revisa cada asignación y la marca «Sin conflicto» o «Conflicto», con la razón. Abajo, unas barras cuentan cuántos papeles tiene cada persona: con tres o más aparece el cuello de botella. Los botones cargan la asignación del curso, el caso «Gabriela en todo» y el caso «Tomás dueño de cliente». La lectura resume cuántos papeles quedan bien.
>
> Se usa en la página: https://aaramirez.github.io/ciclo-de-vida-del-dato/07-roles-y-politicas.html#07-lab-1

## El comité de gobierno y la oficina de gobierno del dato: quién se sienta, cada cuánto y qué decide

Los roles individuales no bastan: hace falta un lugar donde se tomen las decisiones que cruzan dominios, como la definición de «cliente activo», que toca a Comercial y a Finanzas a la vez.

El **comité de gobierno del dato** (*data governance council*) es ese lugar. En Alimentos Ejemplo se reúne **una vez al mes**. Lo preside Valeria, patrocinadora del programa, y lo integran los cinco dueños de dominio, Ricardo (por los sistemas) y Gabriela (secretaria técnica, que prepara la agenda, toma las actas y da seguimiento). El comité **decide**: aprueba definiciones, políticas y estándares, resuelve los conflictos entre dominios, fija prioridades y aprueba o rechaza las excepciones de riesgo medio y alto.

La **oficina de gobierno del dato** (*data governance office*, a veces *data office*) es el equipo que hace funcionar al comité entre una reunión y otra: tres personas en Alimentos Ejemplo, liderada por Gabriela. No decide por los dueños: facilita, mide, documenta, forma y da seguimiento. Una buena regla para distinguirlos: **el comité decide, la oficina prepara y ejecuta lo decidido, los dueños responden y los *stewards* trabajan el dato**.

Una agenda típica del comité mensual cabe en cinco puntos: los acuerdos del mes pasado, el tablero de calidad por dominio (capítulo 10), una decisión grande con su propuesta ya preparada por la oficina (por ejemplo, la definición de «cliente activo»), las excepciones pendientes y los riesgos nuevos. Si la reunión se llena de explicaciones técnicas, la oficina no preparó bien el material.

## El director de datos (CDO) y la jefa de datos: dónde cuelga el gobierno en el organigrama

El **director de datos** (CDO, *Chief Data Officer*) es el ejecutivo que responde por la estrategia y el gobierno del dato en toda la empresa. No es un cargo que toda empresa tenga: en muchas el papel lo hace una gerencia de datos más modesta. En Alimentos Ejemplo no hay CDO; está **Gabriela, jefa de datos y gobierno del dato**, que reporta a Valeria.

¿Dónde conviene colgar el gobierno? No hay una respuesta única, y las opciones tienen costos:

- **Bajo finanzas** (el caso de Alimentos Ejemplo): ventaja, el patrocinio de quien ve el costo de las cifras que no cuadran; riesgo, que el gobierno se perciba como «cosa de finanzas».
- **Bajo tecnología:** ventaja, cercanía con los sistemas; riesgo, que el gobierno se confunda con la administración de plataformas y el negocio no se sienta dueño.
- **Bajo la dirección general:** ventaja, autoridad para arbitrar entre áreas; riesgo, distancia del trabajo diario.

Lo que sí es común: el patrocinio debe estar en un nivel que pueda arbitrar entre áreas. Un gobierno sin patrocinio se convierte en sugerencias.

## Política, estándar, procedimiento y guía: cuatro niveles de documento

Los papeles se vuelven reales cuando hay reglas escritas. Pero «escribir reglas» suele producir un solo documento gigante que mezcla todo, y nadie lo lee. La solución es separar cuatro niveles, cada uno con su propio ritmo de cambio y su propio aprobador.

- La **política** (*policy*) dice qué se busca y quién decide. La aprueba el comité y cambia poco. Ejemplo: «Todo dato de cliente tiene un dueño nombrado y una definición escrita».
- El **estándar** (*standard*) fija una regla obligatoria y medible. Ejemplo: «El teléfono se guarda con el formato 555-NNN-NNNN y el correo se valida al teclearlo».
- El **procedimiento** (*procedure*) explica cómo se hace, paso a paso: «1. Buscar al cliente. 2. Si existe, actualizarlo. 3. Si no, darlo de alta».
- La **guía** (*guideline*) da consejos que no son obligatorios: «Antes de pedir un dato nuevo, mira si el catálogo ya lo tiene».

*Diagrama: **Cuatro niveles de documento.** Cuatro filas, de arriba abajo: política (el porqué y quién decide), estándar (qué se exige, medible), procedimiento (cómo se hace, paso a paso) y guía (consejo, no obligatorio). A la derecha, un ejemplo de cada una sobre datos de cliente de Alimentos Ejemplo. Arriba es más estable; abajo hay más detalle y más cambios.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/07-roles-y-politicas.html#07-diagrama-3))

Conviene fijarse en la regla que une los niveles: **cada nivel remite al de arriba**. El estándar del teléfono existe porque una política dice que los datos de cliente se capturan con calidad; el procedimiento del alta existe para cumplir ese estándar. Si un procedimiento no responde a ningún estándar, es un trámite sin razón. Si una política no tiene estándares debajo, es una declaración de buenas intenciones que nadie puede comprobar.

En el segundo laboratorio escribes un documento sobre acceso, calidad o retención, marcas qué contiene y ves qué tipo de documento resulta. El resultado más común y más instructivo es el de «mezcla»: un documento con principio, regla y pasos a la vez, que conviene partir en tres.

> **Laboratorio interactivo: Redactor de políticas**
>
> Elige un tema (acceso, calidad o retención) y marca qué campos incluye tu documento: principio y responsable, regla obligatoria y medible, pasos numerados o consejo opcional. El laboratorio arma el texto con frases de ejemplo y te dice si lo que escribiste es una política, un estándar, un procedimiento o una guía. Si marcas más de un campo, te avisa que mezclaste niveles y te sugiere cómo partirlo. Los plazos del ejemplo son ilustrativos.
>
> Se usa en la página: https://aaramirez.github.io/ciclo-de-vida-del-dato/07-roles-y-politicas.html#07-lab-2

## Matriz RACI de las decisiones de datos

Cuando varias personas participan en una decisión, la pregunta «¿quién es responsable de qué?» necesita una tabla. La **matriz RACI** (*Responsible, Accountable, Consulted, Informed*; responsable, quien rinde cuentas, consultado, informado) pone en las filas las decisiones y en las columnas a las personas o los roles, y en cada celda una letra:

- **R** (*Responsible*, responsable): hace el trabajo.
- **A** (*Accountable*, quien rinde cuentas): responde por el resultado y tiene la última palabra. Hay **una sola A por fila**; con dos, nadie responde.
- **C** (*Consulted*, consultado): da su opinión antes de que se decida.
- **I** (*Informed*, informado): se entera después.

*Diagrama: **La RACI de seis decisiones de datos.** Una tabla con seis filas (aprobar la definición de «cliente activo», aprobar una política, corregir un duplicado, dar acceso a un dato Confidencial, hacer la copia diaria y fijar un plazo de retención) y cinco columnas (comité, Marcela, Diana, Ricardo y Gabriela). Cada fila tiene exactamente una A. Las celdas con A y con R se resaltan; las vacías se dejan punteadas.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/07-roles-y-politicas.html#07-diagrama-4))

Algunas lecturas de la figura. La definición de «cliente activo» la **aprueba el comité** (A), pero la redactan Marcela y Diana (R); Ricardo solo se entera porque no cambia nada en sus sistemas hasta que se implemente. La corrección de un duplicado de cliente es de Marcela (A): es su dominio, aunque la hagan Diana y Ricardo. Y la copia de seguridad es de Ricardo de principio a fin (A/R): ahí nadie más decide. Una RACI útil cabe en una página y se revisa una vez al año; si pasa de veinte filas, nadie la consulta.

La **clasificación de los datos** que decide quién puede ver qué (Público, Interno, Confidencial y Secreto) la tiene el [capítulo 13](https://aaramirez.github.io/ciclo-de-vida-del-dato/13-seguridad-y-cumplimiento.html); lo que importa aquí es que ahí también el dueño decide y el custodio ejecuta.

## Que se cumpla: incentivos, excepciones y auditoría

Una política sin consecuencias es una sugerencia. Hay tres piezas para que se cumpla.

**Incentivos.** Lo que se mide y se reconoce se hace. Una meta de calidad de datos en la evaluación de desempeño de cada dueño de dominio, o el tablero de calidad que se muestra en el comité cada mes (capítulo 10), cambian el comportamiento más que cualquier circular. El incentivo más fuerte es hacer que lo correcto sea lo fácil: un formulario que valida solo, como el del [capítulo 3](https://aaramirez.github.io/ciclo-de-vida-del-dato/03-capturar-y-almacenar.html), cumple la política sin que nadie la lea.

**Excepciones.** Las reglas tienen excepciones legítimas, y es mejor tramitarlas que ignorarlas. Una excepción buena se pide por escrito, se evalúa según su riesgo, la decide quien corresponde, se registra **con fecha de vencimiento** y se revisa al vencer.

*Diagrama: **El flujo de una excepción.** Seis pasos: el área la pide por escrito, la oficina de gobierno evalúa el riesgo, se decide (el dueño si el riesgo es bajo; el comité si es medio o alto), se registra con fecha de vencimiento, la auditoría la revisa al vencer y, por último, se cierra o se renueva con una nueva razón. El ejemplo: Ventas pide guardar una hoja de clientes tres meses más mientras migra el CRM.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/07-roles-y-politicas.html#07-diagrama-5))

**Auditoría.** Alguien que no sea el dueño comprueba por muestreo si se cumple lo escrito: si cada conjunto de datos del catálogo tiene dueño, si las excepciones vencidas se cerraron, si los accesos Confidenciales se revisaron en el plazo. En Alimentos Ejemplo, la oficina de Gabriela revisa cada trimestre una muestra y lo informa al comité. La auditoría interna o externa (la que hace el equipo de control de la empresa) mira que el sistema de control funcione, no solo los datos.

## Con qué se sostiene: la tecnología de los roles y las políticas

Los roles y las políticas se escriben en papel, pero se **aplican con sistemas**:

- El **ERP y el CRM** tienen roles de usuario y permisos por pantalla o por campo. Ahí el custodio configura lo que el dueño decide.
- La **gestión de identidades y accesos** (IAM, *Identity and Access Management*) centraliza quién entra a qué. Se explica a fondo en el curso «[Protección de datos](https://aaramirez.github.io/proteccion-de-datos/)».
- Un **catálogo de datos**, como DataHub o OpenMetadata (de código abierto) o Collibra, Alation y Microsoft Purview (comerciales), guarda el propietario y el *steward* de cada conjunto de datos y los muestra a quien lo busca. Es el «directorio de porteros y administradores» de la empresa; el capítulo 12 lo explica y el 16 compara las herramientas.
- Un **gestor de documentos o una wiki** guarda las políticas con su versión y su aprobador; un **sistema de tickets** registra las excepciones.

### Práctica (en el navegador): Compara los roles de dos políticas públicas

Abre en el navegador, sin registrarte, la [política de gobierno de datos de la Universidad de Colorado (APS 6010)](https://www.cu.edu/sites/default/files/aps/79191-aps-6010-data-governance/aps/6010.pdf) (**APS**, *Administrative Policy Statement*, declaración de política administrativa) y la [página de roles de gobierno de datos de la Universidad de Iowa](https://hub.data.uiowa.edu/data-governance/data-governance-roles). Si lees español, abre además la [política de gobierno de datos de la Agencia Atenea de Colombia](https://agenciaatenea.gov.co/sites/default/files/2025-12/PO4_DE_Politica_Gobierno_Datos_V1.pdf).

1. En cada documento, busca la palabra *owner*, *trustee* o «propietario» (o «dueño») y copia su definición en una línea.
2. Busca *steward* (o «custodio») y *custodian*, y anota quién hace qué.
3. Anota qué decisiones reserva el documento a un comité o consejo y cuáles deja a cada dueño.
4. Marca una regla que no se podría cumplir sin una herramienta (por ejemplo, saber quién tiene acceso a qué).

**Qué observar:** que cada fuente nombra al dueño a su manera: la de Colorado y la de Iowa usan *data trustee* (fiduciario del dato), que equivale al dueño de este curso, y Atenea dice «Propietario del Dato (*Data Owner*)». Si las tres fuentes definen los roles igual (no lo hacen, y en la agencia colombiana el custodio es un *steward*), qué decisiones se reservan al comité y cuál de las reglas pediría una herramienta. Son ejemplos públicos de otras instituciones, no de Alimentos Ejemplo; a diciembre de 2026 los textos pueden haber cambiado.

> **Un caso real.** Un patrón que se repite en muchas empresas, contado de forma genérica: se crea un comité de gobierno con demasiada gente, con reuniones largas y sin material preparado, y a los pocos meses solo va una parte. Los programas que se recuperan hacen lo mismo: reducen el comité a los dueños de los dominios con más conflictos, acortan la reunión, fijan un orden del día corto y exigen que toda decisión llegue con una propuesta escrita de la oficina. La lección es que la preparación y el tamaño del comité importan más que la jerarquía de quienes se sientan.

La idea clave: **Un dato sin dueño nombrado es un dato de nadie: el rol se escribe con nombre, no con cargo genérico.**

### Pruébate

- **¿Por qué Ricardo, jefe de TI, es custodio y no dueño del dominio cliente?**
  Respuesta: Porque el custodio guarda y protege los sistemas y ejecuta lo que otros deciden, mientras que el dueño responde por el negocio del dominio y decide su significado y su uso. Si el custodio también decide, se aprueba a sí mismo los accesos y nadie controla.
- **¿Qué diferencia hay entre el comité de gobierno y la oficina de gobierno del dato?**
  Respuesta: El comité decide (aprueba definiciones, políticas y excepciones, y arbitra conflictos entre dominios) y se reúne una vez al mes. La oficina prepara las propuestas, mide, documenta y da seguimiento entre una reunión y otra, pero no decide por los dueños.
- **¿Qué pasa si Gabriela es dueña de todos los dominios?**
  Respuesta: Se vuelve un cuello de botella, el negocio deja de responder por sus datos y ella decide y controla a la vez. El gobierno no es una persona: es un reparto de decisiones entre quienes responden por el negocio.
- **Un documento dice «Los clientes inactivos se eliminan a los tres años, salvo litigio, así: 1. Listar. 2. Confirmar. 3. Eliminar». ¿Qué nivel es?**
  Respuesta: Es una mezcla: la regla medible («tres años») es de un estándar y los pasos son de un procedimiento; falta además la política que respalda ambos. Conviene partirlo en tres documentos enlazados.
- **¿Por qué debe haber una sola A por fila en una matriz RACI?**
  Respuesta: Porque con dos responsables de rendir cuentas, ninguno responde por el resultado completo y la decisión se detiene o se duplica.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el **gobierno federado** y en qué se diferencia de un gobierno centralizado de datos?
   Pista: busca «federated data governance» y mira qué se decide en el centro y qué en cada dominio.
2. ¿Qué es la **segregación de funciones** (*segregation of duties*) y por qué evita que una sola persona apruebe y ejecute un acceso?
   Pista: busca «segregación de funciones control interno».
3. ¿Qué función cumple el **delegado de protección de datos** (DPO, *Data Protection Officer*) y en qué se distingue de un steward?
   Pista: busca «delegado de protección de datos funciones» en la página de una autoridad de datos personales.
4. ¿Qué otros marcos de roles existen además de RACI, como RASCI o RAPID?
   Pista: busca «RACI vs RASCI vs RAPID».

### Para saber más

- [DAMA International: el DMBOK](https://dama.org/learning-resources/dama-data-management-body-of-knowledge-dmbok/) · referencia
- [Universidad de Colorado: política de gobierno de datos APS 6010 (inglés)](https://www.cu.edu/sites/default/files/aps/79191-aps-6010-data-governance/aps/6010.pdf) · ejemplo de política
- [Universidad de Iowa: roles de gobierno de datos (inglés)](https://hub.data.uiowa.edu/data-governance/data-governance-roles) · ejemplo de roles
- [Agencia Atenea (Colombia): política de gobierno de datos](https://agenciaatenea.gov.co/sites/default/files/2025-12/PO4_DE_Politica_Gobierno_Datos_V1.pdf) · ejemplo en español
- [Curso «Protección de datos»: control de accesos](https://aaramirez.github.io/proteccion-de-datos/) · curso hermano

---

# Modelos de madurez y cómo se arranca un programa de gobierno

*Gabriela Ferreyra ya tiene roles y un comité; ahora Valeria le pregunta cuánto le falta y por dónde empezar, porque la gerencia no va a esperar años para ver resultados. Este capítulo enseña a medir en qué punto está una empresa con los modelos de madurez que existen (y qué pasó con el modelo de madurez del CMMI Institute), a convertir ese diagnóstico en una hoja de ruta con victorias tempranas y a medir el programa. Harás dos laboratorios: autoevaluar un dominio y armar la hoja de ruta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ciclo-de-vida-del-dato/08-madurez-y-arranque.html.

Con los roles nombrados en el [capítulo 7](https://aaramirez.github.io/ciclo-de-vida-del-dato/07-roles-y-politicas.html), **Gabriela Ferreyra** tiene un comité que se reúne una vez al mes en **Alimentos Ejemplo**, una empresa ficticia de alimentos envasados. La directora financiera, **Valeria Saavedra**, que preside el comité, le hace la pregunta que le hacen a todo programa de datos: «¿en qué punto estamos y cuánto nos falta?». Y la pregunta que sigue: «¿qué podemos mostrar antes de fin de año?». Este capítulo responde las dos. No tiene código ni requiere formación técnica.

## La escalera: de apagar incendios a gestionar datos como un activo

Una empresa que cuida bien sus datos no nació así. Subió por peldaños, y cada uno sostiene al siguiente. Pensemos en cómo aprende alguien a cocinar. Al principio improvisa con lo que hay en la nevera (y a veces sale bien, por suerte). Después repite sus platos favoritos. Luego anota las recetas para que otros las cocinen. Más tarde mide tiempos y costos, y por último mejora continuamente el menú. Nadie pasa de la improvisación a la gestión del menú de un salto.

> **Imagínalo así.** La escalera del cocinero. Improvisar, repetir, escribir la receta, medir y mejorar: los cinco peldaños de la cocina son los cinco niveles de **madurez** (*maturity*) de una empresa con sus datos. Subir exige hacer bien el escalón de abajo; saltarse uno es la manera más común de tropezar.

Un **modelo de madurez** (*maturity model*) es esa escalera escrita: una escala de niveles con la descripción de cómo se ve cada uno. Los nombres cambian de un modelo a otro, pero casi todos descienden de una idea del mundo del software, el CMMI (*Capability Maturity Model Integration*, integración de modelos de madurez de capacidades), y usan cinco niveles. Este curso usa estos cinco:

1. **Inicial**: se apagan incendios; cada persona hace lo que puede.
2. **Repetible**: algunos equipos lo hacen siempre igual, pero no está escrito para toda la empresa.
3. **Definido**: hay reglas y roles escritos y aprobados que valen para todos.
4. **Gestionado**: se mide y se actúa sobre lo medido.
5. **Optimizado**: se mejora de forma continua y los datos se tratan como un activo en cada decisión.

*Diagrama: **La escalera de madurez.** Cinco peldaños que suben a la derecha: inicial, repetible, definido, gestionado y optimizado. Cada uno trae una señal de Alimentos Ejemplo: en el primero dos informes dan cifras distintas y nadie sabe por qué; en el tercero, la definición de «cliente activo» está aprobada por el comité; en el cuarto hay un tablero mensual con semáforo y plan de mejora. Cada peldaño supone el anterior: no se salta de 1 a 4.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/08-madurez-y-arranque.html#08-diagrama-1))

Un detalle que se olvida: **el objetivo no es llegar al nivel 5 en todo**. Un dominio poco crítico puede estar bien en el nivel 2 para siempre. Lo que importa es que cada dominio esté en el nivel que su riesgo y su valor justifican.

## Tres modelos de madurez del dato y su estado a diciembre de 2026

Hay tres referencias que aparecen en casi toda conversación sobre madurez del dato. Una advertencia: **lo que sigue está comprobado a diciembre de 2026 y puede cambiar**, sobre todo en lo que se refiere al DMM.

**El DMM del CMMI Institute** (*Data Management Maturity*, madurez de la gestión de datos). El CMMI Institute lo presentó en 2014 como un modelo de cinco niveles para evaluar la gestión de datos, y ISACA (*Information Systems Audit and Control Association*, asociación de auditoría y control de sistemas de información) adquirió el CMMI Institute en 2016. Hoy el modelo parece **retirado**: el sitio del CMMI Institute ya no tiene la página del DMM (`cmmiinstitute.com/dmm`) y no hay un aviso oficial de retiro, de modo que conviene decirlo con cuidado: «retirado, según el propio sitio, que ya no lo presenta». Lo que sí está vigente es el CMMI mismo: en abril de 2023, ISACA publicó una actualización con tres dominios nuevos, y uno de ellos es **Data Management** (gestión de datos), según su [comunicado de prensa](https://www.isaca.org/about-us/newsroom/press-releases/2023/isaca-updates-cmmi-model-with-three-new-domains-that-help-organizations-improve-quality). Es decir, la idea sigue viva dentro del CMMI, pero el DMM como producto independiente ya no. Si alguien te lo ofrece como «el modelo estándar», pregunta por la fecha.

**DCAM** (*Data Management Capability Assessment Model*, modelo de evaluación de capacidades de gestión de datos). Lo publica el **EDM Council** (*Enterprise Data Management Council*, consejo de gestión de datos empresariales), que en su sitio hoy se presenta como EDM Association, y nació en el sector financiero. Según la [página oficial del marco](https://edmcouncil.org/frameworks/dcam/), la versión vigente es **DCAM v3**: ocho componentes que organizan 34 capacidades y 101 subcapacidades, con una evaluación en tres miradas (quiénes participan, qué tan establecido y repetible es el proceso, y qué evidencia auditable existe). Un punto práctico: la misma página dice que DCAM está disponible **solo para las empresas miembro** del EDM y sus socios autorizados, así que un lector individual no puede descargarlo libremente. A diciembre de 2026, la fuente que manda es la página del EDM.

**La evaluación de DAMA** (*Data Management Maturity Assessment*). El DMBOK (*Data Management Body of Knowledge*), la guía de DAMA (*Data Management Association*) que viste en el [capítulo 6](https://aaramirez.github.io/ciclo-de-vida-del-dato/06-dama-dmbok.html), dedica un capítulo a evaluar la madurez de la gestión de datos. Según descripciones públicas, usa una escala de estilo CMMI, de 0 a 5. Para empezar, el método se puede replicar con una hoja de cálculo; el libro se compra y su texto no está en línea, así que aquí solo se cuenta la idea general.

*Diagrama: **Autoevaluación de Alimentos Ejemplo.** Un mapa de calor con cinco dominios en filas y seis dimensiones en columnas; en cada celda, el promedio de 1 a 5 de dos preguntas. Cliente queda en nivel 2 (calidad y procesos en 1,5); proveedor, el más bajo, en nivel 1 (calidad y procesos en 1,0); producto y empleado en nivel 2; finanzas, la más madura, en nivel 3. Los datos son de ejemplo.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/08-madurez-y-arranque.html#08-diagrama-2))

Ninguno de los tres es obligatorio ni una certificación que la empresa «apruebe». Son lenguajes comunes para decir dónde se está. Para una empresa como Alimentos Ejemplo, con un programa que apenas arranca, conviene un cuestionario corto basado en la idea de DAMA y de las dimensiones de abajo; DCAM tiene más sentido cuando el programa ya existe y se quiere compararse con otros miembros.

## Las dimensiones que se evalúan: estrategia, gobierno, calidad, arquitectura, plataforma y procesos

Un solo número no dice qué arreglar. Por eso los modelos descomponen la madurez en **dimensiones**. Con nombres propios que cambian de un modelo a otro, casi todos revisan lo mismo. Las que usa este curso son seis:

- **Estrategia**: ¿la dirección sabe para qué quiere los datos y hay patrocinio y presupuesto?
- **Gobierno**: ¿hay dueños, *stewards*, comité y políticas, como los del capítulo 7?
- **Calidad**: ¿hay reglas escritas y se mide el cumplimiento (capítulos 9 y 10)?
- **Arquitectura**: ¿se sabe dónde vive cada dato y cómo se conectan los sistemas (capítulos 11, 12 y 14)?
- **Plataforma**: ¿hay dónde guardar, consultar y proteger los datos (copias, accesos, almacén)?
- **Procesos**: ¿el alta, el cambio, la baja y las excepciones de un dato siguen un procedimiento escrito?

Hay un error frecuente: invertir en la plataforma (comprar un catálogo o un almacén) cuando las dimensiones débiles son gobierno y procesos. La herramienta amplifica lo que ya existe; si no hay dueños ni reglas, amplifica el desorden. En el [capítulo 16](https://aaramirez.github.io/ciclo-de-vida-del-dato/16-tecnologia-del-gobierno.html) se retoma.

## Autoevaluación de Alimentos Ejemplo: dónde está cada dominio hoy

Gabriela dedica una tarde por dominio. Se sienta con el dueño y el *steward*, lee doce frases (dos por dimensión) y, para cada una, pone un número de 1 a 5 con **evidencia**: no vale «yo creo que sí», vale «aquí está el documento» o «aquí está el tablero». Una escala uniforme sirve para todas las frases:

| Puntaje | Qué significa |
|---|---|
| 1 | No existe |
| 2 | Se hace por iniciativa de alguien |
| 3 | Está escrito y se hace |
| 4 | Se mide |
| 5 | Se mejora de forma continua |

El resultado (figura de arriba, de ejemplo) cuenta una historia coherente con lo que ya vimos. **Finanzas** está en el nivel 3 porque Valeria y su equipo concilian cada cierre desde hace años. **Cliente** está en el nivel 2: hay una plataforma razonable (el CRM, *Customer Relationship Management*, gestión de la relación con clientes, y el ERP, *Enterprise Resource Planning*, planificación de recursos empresariales), pero la calidad y los procesos están en 1,5: el vendedor da de alta al cliente sin validación, y hay una hoja de cálculo paralela, `clientes_vip_final_v3.xlsx`. **Proveedor** es el más bajo, en el nivel 1, con calidad y procesos en 1,0: el maestro tiene 1.240 registros para 1.104 proveedores reales y un proveedor dado de alta cuatro veces (el caso de «Envases del Litoral», que verás en el capítulo 11). No es casualidad que esos dos dominios sean los que salen en rojo en el tablero de calidad del [capítulo 10](https://aaramirez.github.io/ciclo-de-vida-del-dato/10-medir-la-calidad.html).

Ahora hazlo tú. El laboratorio carga la autoevaluación de cada dominio y te deja mover las doce frases: el radar muestra la forma de la madurez, que importa tanto como el número.

> **Laboratorio interactivo: Autoevaluación**
>
> Elige un dominio de Alimentos Ejemplo (cliente, proveedor, producto, empleado o finanzas); se cargan las respuestas de ejemplo. Mueve cada uno de los doce controles (del 1, «no existe», al 5, «mejora continua») y mira cómo cambia el radar de las seis dimensiones y el nivel general. La lectura te dice cuál es la dimensión más fuerte y cuál la más débil, y avisa cuando el perfil es muy desparejo. Prueba: con «proveedor», sube a 5 las dos frases de plataforma y mira que calidad y procesos siguen en 1,0: la lectura avisa que de nada sirve subir la plataforma si esas dos quedan en el piso.
>
> Se usa en la página: https://aaramirez.github.io/ciclo-de-vida-del-dato/08-madurez-y-arranque.html#08-lab-1

## Del diagnóstico a la hoja de ruta: victorias tempranas y apuestas largas

Un diagnóstico sin plan es un informe más. Para convertirlo en **hoja de ruta** (*roadmap*) se ordenan las iniciativas por dos criterios: cuánto duele lo que arreglan y cuánto cuesta hacerlas. Eso produce dos grupos con tiempos distintos:

- Las **victorias tempranas** (*quick wins*) rinden en semanas y son visibles: nombrar los *stewards* de producto y empleado, aprobar la definición de «cliente activo» o validar el alta de clientes. Su función política es tan importante como la técnica: sin ellas, el patrocinio se agota.
- Las **apuestas largas** tardan trimestres y cuestan mucho: un catálogo de datos con linaje, o un registro de oro de cliente. Son las que más cambian la empresa, pero necesitan lo anterior (dueños, definiciones) y un patrocinio que resista.

*Diagrama: **La hoja de ruta de cuatro trimestres.** En el primero, tres victorias tempranas (*stewards* de producto y empleado, definición de «cliente activo» y validación del alta en el CRM); en el segundo, la depuración de proveedores duplicados y el tablero mensual de calidad; en el tercero, el calendario de retención y el catálogo con linaje; en el cuarto, el registro de oro de cliente. Bajo cada columna, dos barras: el esfuerzo del trimestre (nunca más de 10) y el beneficio acumulado, que sube de 13 a 33 puntos.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/08-madurez-y-arranque.html#08-diagrama-3))

Cada iniciativa se comprueba con dos preguntas: ¿depende de otra que aún no está lista? (el registro de oro necesita la definición de «cliente activo»), y ¿cabe en la capacidad del equipo del trimestre? Una oficina de tres personas no puede con diez frentes a la vez.

> **Laboratorio interactivo: Hoja de ruta**
>
> Arrastra las ocho iniciativas a los trimestres (o usa el botón «Mover →» de cada una, que sirve con teclado y en celular). Una figura muestra el esfuerzo de cada trimestre contra la capacidad de 10 y el beneficio acumulado. El laboratorio avisa si una iniciativa va antes de aquello de lo que depende, si un trimestre se pasa de capacidad, si no hay victoria temprana en el primero o si empiezas por una apuesta larga. La casilla de patrocinio simula qué pasa si Valeria y el comité dejan de respaldar el programa. El botón «Cargar un plan razonable» deja el de la figura.
>
> Se usa en la página: https://aaramirez.github.io/ciclo-de-vida-del-dato/08-madurez-y-arranque.html#08-lab-2

## Cómo se mide el programa: indicadores de gobierno, adopción y valor

El programa de gobierno también se gobierna con números. Gabriela mide tres familias:

- **Gobierno** (¿existe lo que dijimos?): porcentaje de dominios con dueño y *steward* nombrados, políticas aprobadas, excepciones vencidas. En Alimentos Ejemplo, hoy hay dueño en cinco de cinco dominios y *steward* en tres de cinco.
- **Adopción** (¿lo usa la gente?): fracción de las decisiones del comité que se ejecutan, consultas al glosario del capítulo 12, asistencia al comité.
- **Valor** (¿mejoró el negocio?): cumplimiento de calidad por dominio (cliente en 92,3 % y proveedor en 94,8 %, rojos en noviembre), cantidad de informes que no coinciden, horas de conciliación al cierre mensual.

*Diagrama: **El ciclo de medición del programa.** Arriba, cuatro pasos que se repiten cada trimestre: diagnosticar, priorizar, ejecutar un dominio a la vez y medir. Abajo, las tres familias de indicadores: gobierno (¿existe lo que dijimos?), adopción (¿lo usa la gente?) y valor (¿mejoró el negocio?), con tres ejemplos en cada una.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/08-madurez-y-arranque.html#08-diagrama-4))

Dos reglas prácticas. **Pocos indicadores, siempre los mismos:** un tablero de cuarenta no lo mira nadie. Y **el valor se traduce a dinero cuando se pueda**, como horas de trabajo ahorradas en la conciliación del cierre o ventas que no se pierden por un cliente duplicado; el curso «[Árboles de valor](https://aaramirez.github.io/arboles-de-valor/)» enseña a conectar un indicador con el resultado de la empresa. Lo que no se puede traducir se deja como indicador de calidad, sin inventar un monto.

## Los fracasos típicos: gobierno burocrático, sin patrocinio, sin herramientas o sin incentivos

Los programas de gobierno fracasan casi siempre por las mismas cuatro razones, y casi nunca por falta de conocimiento técnico.

*Diagrama: **Cuatro fracasos y su antídoto.** Cuatro recuadros naranjas con el síntoma (gobierno burocrático, sin patrocinio, sin herramientas, sin incentivos) y debajo, en verde, la respuesta de cada uno: empezar por un dominio que duele y por una decisión concreta; una patrocinadora que arbitre entre áreas; automatizar primero lo que más se repite; metas y reconocimiento ligados a la calidad del dominio.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/08-madurez-y-arranque.html#08-diagrama-5))

- **Gobierno burocrático.** Se escriben quince políticas y se crean cuatro comités antes de resolver un solo problema. La gente aprende que «gobierno» es sinónimo de formularios. El antídoto es empezar por un dominio que duele (cliente) y una decisión concreta (la definición de «cliente activo»).
- **Sin patrocinio.** El comité decide, pero nadie con autoridad hace cumplir. Basta una excepción que quede sin respuesta para que el programa pierda credibilidad. El antídoto es una patrocinadora que pueda arbitrar entre áreas, como Valeria.
- **Sin herramientas.** Todo se hace a mano en hojas de cálculo y correos, y el equipo de tres personas se agota en la logística. El antídoto es automatizar primero lo que más se repite (la validación del alta, la medición mensual de calidad). Ojo con el extremo opuesto: una herramienta sin dueños ni reglas es un inventario caro.
- **Sin incentivos.** Cumplir no premia y no cumplir no cuesta. El antídoto es ligar metas y reconocimiento a la calidad del dominio, y hacer lo correcto lo más fácil.

### Práctica (en el navegador): Mira cómo se describen DCAM y el CMMI hoy

No necesitas registrarte. Abre la [página de DCAM del EDM Council](https://edmcouncil.org/frameworks/dcam/), el [comunicado de ISACA sobre el CMMI de 2023](https://www.isaca.org/about-us/newsroom/press-releases/2023/isaca-updates-cmmi-model-with-three-new-domains-that-help-organizations-improve-quality) y la [página del DMBOK de DAMA](https://dama.org/learning-resources/dama-data-management-body-of-knowledge-dmbok/).

1. En la página de DCAM, anota la versión que presenta, cuántos componentes y capacidades tiene y quién puede usarlo.
2. En el comunicado de ISACA, busca el dominio de gestión de datos y anota qué dice que ayuda a hacer. Busca también si menciona el «DMM» (no lo menciona).
3. En la página de DAMA, mira qué materiales son gratuitos y cuáles se compran.
4. Elige un dominio de tu propia área y contesta, con una hoja de cálculo, las doce frases del laboratorio de autoevaluación con puntajes de 1 a 5, anotando la evidencia de cada uno.

**Qué observar:** cuál de los tres puedes usar sin pagar, qué te dice cada página sobre el estado actual (versión, fecha) y qué dimensión salió más baja en tu propia área. Las páginas cambian: la fecha en que las leíste (diciembre de 2026) es parte de la respuesta.

> **En la práctica.** Una autoevaluación honesta sirve porque se repite. Haz la primera con evidencia, guárdala con la fecha y repítela cada seis meses con las mismas doce frases. Lo que mueve a la dirección no es el nivel que sacas, sino el cambio entre una medición y la siguiente: «subimos cliente del 2,1 al 3,0 en seis meses».

La idea clave: **Se gobierna primero lo que duele y se mide lo que se logra: la madurez es un camino, no un título.**

### Pruébate

- **¿Qué pasó con el DMM del CMMI Institute y cómo lo dirías con cuidado?**
  Respuesta: Presentado en 2014, hoy parece retirado como producto: el sitio del CMMI Institute ya no tiene su página y no hay un aviso oficial de retiro, así que se dice «retirado, según el propio sitio, que ya no lo presenta». La idea sigue en el CMMI, que desde 2023 tiene un dominio de gestión de datos.
- **¿Por qué DCAM no es un marco que cualquiera pueda descargar?**
  Respuesta: Porque, según el sitio del EDM, está disponible exclusivamente para las empresas miembro y sus socios autorizados.
- **Un dominio saca 3 en plataforma y 1 en procesos. ¿Qué conviene hacer primero?**
  Respuesta: Subir procesos (y lo que esté en 1 o 2): la plataforma ya existe y una herramienta mejor amplifica el desorden si no hay procedimientos escritos.
- **¿Por qué no se empieza por el registro de oro de cliente, que es lo que más beneficio da?**
  Respuesta: Porque es una apuesta larga que depende de dueños y de una definición aprobada, y sin victorias tempranas antes el patrocinio se agota antes de verla terminada.
- **¿Por qué hay que ligar la madurez a la evidencia?**
  Respuesta: Porque sin evidencia («aquí está el documento, aquí el tablero») la autoevaluación se infla por optimismo y no se puede repetir ni comparar entre mediciones.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el CMMI y por qué nació en el mundo del software?
   Pista: busca «CMMI historia Software Engineering Institute Carnegie Mellon».
2. ¿Qué es un **cuadro de mando integral** (*balanced scorecard*) y en qué se parece a medir un programa de gobierno?
   Pista: busca «balanced scorecard Kaplan Norton explicación».
3. ¿Qué diferencia hay entre **madurez** y **capacidad** en un modelo de evaluación?
   Pista: busca «capability level vs maturity level CMMI».
4. ¿Qué es un **registro de oro** (*golden record*) y qué técnicas se usan para armarlo a partir de registros duplicados?
   Pista: busca «golden record master data matching merging».

### Para saber más

- [EDM Council: el marco DCAM (inglés)](https://edmcouncil.org/frameworks/dcam/) · referencia
- [ISACA: actualización del CMMI con el dominio de gestión de datos, abril de 2023 (inglés)](https://www.isaca.org/about-us/newsroom/press-releases/2023/isaca-updates-cmmi-model-with-three-new-domains-that-help-organizations-improve-quality) · referencia
- [DAMA International: el DMBOK (inglés)](https://dama.org/learning-resources/dama-data-management-body-of-knowledge-dmbok/) · referencia
- [Curso «Árboles de valor»: del indicador al EBITDA](https://aaramirez.github.io/arboles-de-valor/) · curso hermano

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

---

# Almacén, lakehouse y malla de datos: cómo cambian el ciclo de vida

*Ricardo Sandoval propone mover los datos de ventas de Alimentos Ejemplo a un lago nuevo, más barato y flexible, y alguien más habla de una «malla de datos». Gabriela Ferreyra hace una sola pregunta: cuando eso esté funcionando, ¿quién responderá por la calidad, el catálogo y la retención de «ventas diarias»? Este capítulo no enseña a construir ninguna plataforma (eso es de «Ingeniería de datos»): enseña qué cambia en el gobierno cuando los datos viven en un almacén, un lago, un lakehouse o una malla, qué es un producto de datos y cómo se borra de verdad en una plataforma que guarda versiones. Harás dos laboratorios y dos prácticas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ciclo-de-vida-del-dato/14-arquitecturas-y-ciclo-de-vida.html.

**Gabriela Ferreyra**, jefa de datos y gobierno del dato de **Alimentos Ejemplo** (empresa ficticia, con datos sintéticos), escucha dos propuestas el mismo lunes. **Ricardo Sandoval**, jefe de tecnología, quiere llevar los datos de ventas a un lago nuevo: guarda de todo y cuesta menos. Y alguien del comité menciona una «malla de datos» que vio en una conferencia. Gabriela no discute la tecnología: ya hay un almacén de datos, con la carga nocturna de las 02:00, que alimenta el tablero «Ventas · noviembre 2026». Lo que pregunta es otra cosa: **si cambiamos de arquitectura, ¿quién responde por la calidad, por el catálogo y por la retención de «ventas diarias»?** La respuesta del capítulo es que la arquitectura cambia dónde viven los datos, pero no quién responde por ellos.

**Lo que no se repite aquí.** Cómo se construye un almacén, un lago, un lakehouse o una malla, con sus tablas, sus capas y sus herramientas, está en el curso [«Ingeniería de datos»](https://aaramirez.github.io/ingenieria-de-datos/): [el almacén](https://aaramirez.github.io/ingenieria-de-datos/05-data-warehouse.html), [el lago y el lakehouse](https://aaramirez.github.io/ingenieria-de-datos/06-data-lake-y-lakehouse.html) y [los patrones de plataformas](https://aaramirez.github.io/ingenieria-de-datos/13-patrones-de-plataformas.html). Aquí se mira lo que a una empresa le toca **gobernar**.

Repaso en una línea: [el capítulo 4](https://aaramirez.github.io/ciclo-de-vida-del-dato/04-usar-y-transformar.html) presentó los **contratos de datos** y el [capítulo 12](https://aaramirez.github.io/ciclo-de-vida-del-dato/12-metadatos-catalogo-linaje.html) el catálogo y el linaje de «clientes activos», que pasa por `dw.dim_cliente`, `dw.fact_ventas` y la vista `dw.v_clientes_activos`. Este capítulo los usa.

## Tres ciudades, tres maneras de gobernar: el almacén ordenado, el lago libre y la malla federada

Imagina tres ciudades. En la **ciudad planificada**, un alcalde con un plano decide dónde va cada calle y cada edificio, y nadie construye sin permiso: todo es ordenado, pero cada permiso espera en la misma ventanilla. En la **ciudad abierta**, cualquiera construye donde quiera y con lo que quiera: hay mucha energía, pero con el tiempo nadie sabe qué hay en cada esquina. En la **ciudad de barrios**, cada barrio tiene su alcalde y construye por su cuenta, pero todos siguen unas reglas comunes de calles, agua y señales que acordaron entre todos.

> **Imagínalo así.** Tres ciudades. El **almacén de datos** (*data warehouse*) es la ciudad planificada; el **lago de datos** (*data lake*), la ciudad abierta; la **malla de datos** (*data mesh*), la ciudad de barrios con reglas comunes. Las tres funcionan, y las tres se vuelven un problema si se las deja sin gobierno.

- El **almacén** guarda datos ya limpios y modelados, listos para responder preguntas del negocio. Se gobierna **desde el centro**: un equipo decide qué entra y cómo se llama cada cosa. Es el que usa hoy Alimentos Ejemplo.
- El **lago** guarda todo tal como llega (tablas, archivos, registros, documentos) y lo ordena al leer. Es barato y flexible. Si nadie lo gobierna, se convierte en un pantano.
- La **malla** reparte la propiedad de los datos entre los **dominios de datos** del negocio (cliente, producto, proveedor, empleado, finanzas), que los publican como productos, sobre una plataforma común y con reglas acordadas. Se gobierna **de forma federada**.

*Diagrama: **Tres ciudades, tres gobiernos.** Tres recuadros: el almacén (ciudad planificada: un equipo central decide, los datos entran limpios, gobierno desde el centro), el lago (ciudad abierta: entra todo, se ordena al leer, sin catálogo ni dueños se vuelve pantano) y la malla (ciudad de barrios: cada dominio publica sus productos, con reglas comunes y gobierno federado). Al pie, una nota: el lakehouse junta el almacén y el lago en una sola plataforma.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/14-arquitecturas-y-ciclo-de-vida.html#14-diagrama-1))

Fíjate en que ninguna de las tres arquitecturas responde la pregunta de Gabriela por sí sola. Lo que cambia entre una y otra es **dónde está el responsable**: en el centro, en cada zona o en cada dominio. Sin responsable en ninguna parte, el problema es el mismo en las tres. El laboratorio de este capítulo lo muestra con «ventas diarias».

> **Laboratorio interactivo: Tres arquitecturas, tres gobiernos**
>
> Elige una arquitectura (almacén, lago o malla) y mira quién responde, para el conjunto de datos «ventas diarias», por la calidad, por el catálogo y por la retención. Después desmarca «Con dueños nombrados y catálogo» y mira qué queda: las tres preguntas sin respuesta, en cualquiera de las tres arquitecturas. El laboratorio dice también lo que cuesta y lo que da cada una.
>
> Se usa en la página: https://aaramirez.github.io/ciclo-de-vida-del-dato/14-arquitecturas-y-ciclo-de-vida.html#14-lab-1

## Data warehouse y lakehouse: dónde se aplican la calidad, el catálogo y la retención

En un **almacén** clásico, casi todo el gobierno ocurre en un lugar: la carga. Los datos se extraen de los sistemas de origen (el ERP, *Enterprise Resource Planning*, sistema de gestión de la empresa, y el CRM, *Customer Relationship Management*, sistema de clientes y oportunidades, en Alimentos Ejemplo), se transforman y se cargan en tablas ya modeladas. Si una regla de calidad falla, se ve **antes** de que el dato llegue al tablero. El catálogo describe tablas que ya tienen una estructura. Y la retención se aplica sobre tablas, con un calendario como el del [capítulo 5](https://aaramirez.github.io/ciclo-de-vida-del-dato/05-archivo-retencion-eliminacion.html).

Un **lakehouse** (palabra formada con *lake* y *warehouse*, almacén y lago) mezcla las dos cosas: archivos baratos en un almacenamiento de objetos, pero con tablas, transacciones y versiones por encima, como en Delta Lake, Apache Iceberg o Apache Hudi, que son formatos abiertos de tabla. Por eso suele organizarse en **zonas** (cruda, limpia y de consumo, o «bronce, plata y oro», como las llama «Ingeniería de datos»). Y por eso el gobierno se reparte por zona:

- **Zona cruda.** Guarda los datos tal como llegaron. Aquí la regla es que **nadie la edita** y que su retención es **corta**: es la zona más peligrosa porque ahí queda todo, incluido lo que no debía guardarse.
- **Zona limpia.** Aquí se aplican las **reglas de calidad** del [capítulo 9](https://aaramirez.github.io/ciclo-de-vida-del-dato/09-calidad-del-dato.html), se unifican los duplicados y se usa el glosario de negocio. Es donde el *steward* tiene más trabajo.
- **Zona de consumo.** Aquí se publican los conjuntos que se usan: tablas, vistas, productos. Es donde viven el **contrato de datos**, el acceso por rol, las etiquetas de clasificación del [capítulo 13](https://aaramirez.github.io/ciclo-de-vida-del-dato/13-seguridad-y-cumplimiento.html) y el catálogo.

El catálogo y el linaje recorren todas las zonas, y cada zona tiene su propio plazo de retención. La plataforma ayuda, pero las preguntas son las de siempre: ¿qué nivel de clasificación tiene cada tabla?, ¿quién es su dueño?, ¿cuándo se borra?

*Diagrama: **Dónde se aplica cada control.** De izquierda a derecha: las fuentes (ERP, CRM, punto de venta), la zona cruda (retención corta, nadie la edita), la zona limpia (reglas de calidad y glosario) y la zona de consumo (contrato de datos, acceso por rol y etiquetas). Debajo, dos barras que cruzan todas las zonas: el catálogo con el linaje, y la retención, con su plazo y su forma de borrar en cada zona. En un almacén clásico solo existe la zona de consumo.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/14-arquitecturas-y-ciclo-de-vida.html#14-diagrama-2))

Los productos del mercado se agrupan aquí: BigQuery, Snowflake y Redshift son almacenes; Databricks (con Delta Lake) y los servicios sobre Apache Iceberg son lakehouses; y todos ofrecen funciones de gobierno (etiquetas, enmascaramiento, control de acceso) que se nombran en [el capítulo 16](https://aaramirez.github.io/ciclo-de-vida-del-dato/16-tecnologia-del-gobierno.html). Citados como ejemplos públicos, sin recomendar ninguno.

## El pantano de datos: un lago sin catálogo ni dueños

Un lago sin gobierno se llama **pantano de datos** (*data swamp*). Se parece a una bodega con todas las cajas sin etiqueta: hay de todo, pero nadie encuentra nada ni se atreve a tirar nada. El pantano aparece cuando se cumplen tres condiciones a la vez:

- **No hay catálogo**: se busca por el nombre de la carpeta (`ventas_final`, `ventas_final_v2`, `ventas_NO_BORRAR`).
- **No hay dueños**: cuando una tabla falla, nadie responde.
- **No hay plazo de retención**: los archivos se acumulan porque nadie sabe si se pueden borrar.

Es el mismo problema de la hoja `clientes_vip_final_v3.xlsx` del [capítulo 3](https://aaramirez.github.io/ciclo-de-vida-del-dato/03-capturar-y-almacenar.html), pero con terabytes y con una factura de almacenamiento. El pantano **no es un defecto del lago**: es lo que pasa en cualquier arquitectura cuando falta gobierno. Un almacén también puede pudrirse si nadie documenta las tablas.

*Diagrama: **Lago gobernado y pantano.** A la izquierda, el lago gobernado: los archivos llegan con dueño nombrado, se inscriben en el catálogo con su definición y etiqueta, se usan con reglas de acceso y de retención, y se sabe qué hay y se puede borrar. A la derecha, el pantano: llegan sin dueño, sin catálogo, se acumulan sin plazo ni borrado, y nadie sabe qué hay ni de quién es.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/14-arquitecturas-y-ciclo-de-vida.html#14-diagrama-3))

Un lago se salva con tres hábitos baratos y casi ninguno técnico: **nada entra sin dueño nombrado**, **nada se usa sin estar en el catálogo** y **nada se guarda sin un plazo**. Los tres son reglas de gobierno y las puede aplicar una persona antes que una herramienta.

## Malla de datos: los cuatro principios de Zhamak Dehghani, con gobierno federado y datos como producto

La **malla de datos** (*data mesh*) la propuso Zhamak Dehghani en un artículo de mayo de 2019 en el sitio de Martin Fowler, y desarrolló sus cuatro principios en otro de diciembre de 2020. Nace de un problema parecido al de las empresas grandes: un equipo central de datos que no da abasto, que traduce datos de áreas que no conoce y se vuelve cuello de botella. Su respuesta son **cuatro principios**:

1. **Propiedad y arquitectura descentralizadas por dominio** (*domain-oriented decentralized data ownership and architecture*). Cada dominio del negocio es dueño de sus datos. En Alimentos Ejemplo, Marcela responde por cliente, Federico por producto, Sebastián por proveedor, Julieta por empleado y Valeria por finanzas.
2. **Datos como producto** (*data as a product*). Lo que un dominio publica se trata como un producto, con una persona responsable y con compromisos con quien lo consume.
3. **Infraestructura de datos de autoservicio como plataforma** (*self-serve data infrastructure as a platform*). Un equipo de plataforma da herramientas comunes para que los dominios publiquen y consuman sin pedir favores.
4. **Gobernanza computacional federada** (*federated computational governance*). Las reglas comunes las acuerdan los dominios entre todos, y se **verifican de forma automática** en la plataforma, no con un papel.

*Diagrama: **Los cuatro principios de la malla.** Cuatro recuadros: propiedad por dominio (cada dominio es dueño de sus datos), datos como producto (con dueño, definición, calidad prometida y contrato), plataforma de autoservicio (herramientas comunes para publicar sin pedir favores) y gobierno federado (reglas acordadas entre todos y verificadas de forma automática). Fuente: Zhamak Dehghani, 2020.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/14-arquitecturas-y-ciclo-de-vida.html#14-diagrama-4))

El cuarto principio es el que más se parece a lo que ya hizo Gabriela. Su **comité de gobierno del dato**, con los cinco dueños de dominio, Ricardo y ella, es un gobierno federado en pequeño: las reglas comunes (clasificación, glosario, semáforo de calidad) se acuerdan juntos y las aplica cada dominio. Lo que la malla agrega es que esas reglas se vuelvan **código** que la plataforma verifica sola, por ejemplo, que un producto no se publique sin dueño ni etiqueta.

Conviene una advertencia honesta. La malla es una idea de **organización** antes que una tecnología: exige que los dominios tengan personas capaces de producir datos, y una plataforma madura. Con un solo equipo de datos y poca gente en cada área, repartir la propiedad es repartir trabajo que nadie más sabe hacer. Lo que sí sirve a cualquier escala es lo que está en medio de los cuatro principios: dueños con nombre, datos como producto y reglas comunes que se verifican.

## Datos como producto: dueño, definición, calidad prometida y contrato de datos

Un **producto de datos** (*data product*) es un conjunto de datos publicado para que otros lo usen, con alguien que responde por él. La diferencia con una tabla suelta es la de un puesto en el mercado con su etiqueta, su vendedor y su garantía, frente a una caja en la bodega sin nombre. Para que una tabla sea un producto necesita cuatro cosas, además del **contrato**:

- **Dueño**: una persona con nombre que responde por el producto.
- **Definición**: qué cuenta y qué no, en palabras del negocio, y con la misma definición que el glosario del [capítulo 12](https://aaramirez.github.io/ciclo-de-vida-del-dato/12-metadatos-catalogo-linaje.html).
- **Calidad prometida**: un umbral medible, con el semáforo del curso: verde desde 98 %.
- **Plazo de actualización**: cada cuánto se renueva y cuándo está listo.

El **contrato de datos** (*data contract*), que presentó [el capítulo 4](https://aaramirez.github.io/ciclo-de-vida-del-dato/04-usar-y-transformar.html), es el acuerdo que ata esas promesas: qué campos tiene el producto, de qué tipo, qué calidad, con qué frecuencia y con qué aviso se cambia. Si el productor lo cambia sin avisar, el consumidor se entera cuando el tablero se rompe. En la práctica, un contrato se escribe en un archivo de texto que una herramienta puede verificar; el **Open Data Contract Standard** (ODCS), del proyecto Bitol de la Linux Foundation, es una especificación abierta para eso, y las pruebas de **contrato de modelo** de dbt hacen una verificación parecida de columnas y tipos. DataHub, por su parte, trae una entidad llamada *Data Product*, con dominio, dueños y los activos que lo forman. Los tres son ejemplos públicos; lo que importa aquí es lo que el contrato dice, no la herramienta.

El producto de este capítulo es «ventas diarias». Se construye sobre `dw.fact_ventas`, y los tres consumidores son los del linaje del curso: el tablero «Ventas · noviembre 2026», el informe «Cierre mensual de Finanzas» y el modelo «Riesgo de abandono». Su dueña es **Valeria Saavedra**, del dominio finanzas, y **Tomás Quintero**, que ya cuida las cifras de ventas, es el *steward*. La calidad prometida, 98 %, es creíble: en el tablero de calidad de noviembre, finanzas está en 99,5 % (verde).

*Diagrama: **Ficha de «ventas diarias».** Arriba, la fuente: facturas del ERP, con la carga nocturna de las 02:00. En el centro, la ficha del producto: dueña Valeria Saavedra, *steward* Tomás Quintero, definición de ventas netas facturadas del día en USD sin impuestos, calidad prometida de al menos 98 %, actualización cada noche y lista antes de las 7:00, y contrato con campos, tipos y aviso de cambios. Abajo, tres consumidores: el tablero «Ventas · noviembre 2026», el informe «Cierre mensual de Finanzas» y el modelo «Riesgo de abandono».* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/14-arquitecturas-y-ciclo-de-vida.html#14-diagrama-5))

> **Laboratorio interactivo: Ficha de un producto de datos**
>
> Completa la ficha de «ventas diarias»: elige el dueño, la definición, la calidad prometida y el plazo de actualización, y marca el contrato. El laboratorio muestra la ficha y marca cada campo según si lo resuelve bien o deja una pregunta sin respuesta para quien consume el dato. Al final dice si «ventas diarias» cumple como producto, si casi lo cumple o si todavía es solo una tabla.
>
> Se usa en la página: https://aaramirez.github.io/ciclo-de-vida-del-dato/14-arquitecturas-y-ciclo-de-vida.html#14-lab-2

### Práctica (en la terminal): ¿Qué dominios podrían publicar hoy un producto de datos con calidad prometida?

*Esta sección tiene código; si no programas, lee este primer párrafo, mira la salida de ejemplo y salta al laboratorio.* Un producto promete una calidad, y la promesa solo es creíble si el dominio hoy la cumple. La práctica corre el tablero de calidad de noviembre de `cvd-ejemplo`, que se descarga una sola vez con las instrucciones del [capítulo 1](https://aaramirez.github.io/ciclo-de-vida-del-dato/01-el-dato-como-activo.html) y el `README.md` del proyecto. Desde la carpeta `cvd-ejemplo`:

```
# Windows
python -m cvd calidad --tablero

# macOS y Linux
python3 -m cvd calidad --tablero
```

La primera parte de la salida real:

```
Tablero de calidad · 2026-11 (semáforo: verde ≥ 98,0 %, ámbar ≥ 95,0 %, rojo debajo)

dominio    exactitud  completitud  oportunidad  consistencia  unicidad  validez  promedio  
---------  ---------  -----------  -----------  ------------  --------  -------  ----------
cliente    96,2 Á     91,5 R       88,0 R       93,4 R        90,6 R    94,1 R   92,3 rojo 
producto   99,1 V     98,7 V       97,5 Á       98,9 V        99,6 V    99,2 V   98,8 verde
proveedor  97,8 Á     95,2 Á       93,1 R       96,0 Á        89,0 R    97,4 Á   94,8 rojo 
finanzas   99,7 V     99,5 V       98,8 V       99,3 V        99,9 V    99,6 V   99,5 verde
empleado   98,5 V     97,9 Á       95,4 Á       98,1 V        99,8 V    98,7 V   98,1 verde
(V = verde, Á = ámbar, R = rojo)
```

1. Para cada dominio, anota si hoy podría prometer «al menos 98 %» sin romper la promesa en el primer mes (la columna «promedio»).
2. Mira las seis dimensiones de `producto` y `empleado`: ambos tienen promedio verde, pero cada uno tiene dimensiones en ámbar. ¿Qué prometerías en el contrato de cada uno?
3. Mira `cliente` y `proveedor`: están en rojo. ¿Qué tendría que pasar antes de publicarlos como productos?

**Qué observar:** que solo `finanzas` (99,5 %), `producto` (98,8 %) y `empleado` (98,1 %) están en verde, y que `cliente` (92,3 %) y `proveedor` (94,8 %) están en rojo. Un contrato no sirve para esconder la calidad: obliga a decirla, y un dominio en rojo no debe prometer lo que no cumple. Observa también que un promedio verde puede esconder una dimensión en ámbar, como la oportunidad de `empleado` (95,4 %). Los datos son una muestra sintética del ejemplo, no la empresa entera.

## Retención y eliminación en un lakehouse: tablas versionadas, historia de cambios y borrado real

Las tablas de un lakehouse **guardan versiones**: cada cambio queda registrado y se puede «viajar en el tiempo» a cómo estaba la tabla ayer. Es una gran ventaja para auditar y corregir errores. Pero es un problema para el borrado: **el dato borrado sigue en una versión vieja**. El cliente que pide su supresión desaparece de la tabla actual, pero su fila sigue en los archivos de las versiones anteriores, hasta que alguien limpie esas versiones.

Piensa en el libro de contabilidad de antes, en el que un error no se borraba con goma sino que se tachaba con una línea y se escribía la corrección al lado. Así funcionan, a propósito, los formatos de tabla: tachan, no borran. En términos de gobierno, esto cambia tres cosas:

- **Borrar es un proceso de varios pasos**, no una orden. Primero se marca la fila como borrada, después se reescriben los archivos sin ella (**compactación**) y por último se **limpian las versiones viejas** (en Delta, con `VACUUM`; en Iceberg, con la expiración de *snapshots*, es decir, de versiones guardadas). Solo tras el último paso el dato desaparece del disco.
- **El plazo de retención de las versiones es una decisión de gobierno.** Cuanto más atrás se pueda viajar en el tiempo, más tiempo vive el dato «borrado». Hay que elegir entre auditar con una historia larga y borrar con rapidez, y esa elección la hace el dueño con el área jurídica, no el ingeniero por omisión.
- **Las otras copias no se enteran.** La zona cruda, las copias de seguridad, las réplicas y los informes ya exportados tienen su propio ciclo, como se vio en [el capítulo 5](https://aaramirez.github.io/ciclo-de-vida-del-dato/05-archivo-retencion-eliminacion.html). Una técnica que se usa para las columnas más sensibles es el **borrado criptográfico** (*crypto-shredding*): se cifran los datos de cada persona con su propia llave y borrar a la persona es destruir su llave.

*Diagrama: **Cómo se borra de verdad en un lakehouse.** Cuatro pasos en columna: llega el pedido de supresión (un DELETE sobre la tabla); la fila deja de verse, aunque el archivo original sigue ahí; la compactación reescribe los archivos sin la fila; y la limpieza de versiones viejas (`VACUUM` en Delta o la expiración de *snapshots* en Iceberg) borra del disco lo antiguo. Aparte, y con su propio plazo, quedan la capa cruda, las copias de seguridad y los informes.* ([ver el diagrama](https://aaramirez.github.io/ciclo-de-vida-del-dato/14-arquitecturas-y-ciclo-de-vida.html#14-diagrama-6))

Cómo se hace cada paso, con los comandos de cada formato, está en [«Ingeniería de datos», capítulo 11](https://aaramirez.github.io/ingenieria-de-datos/11-retencion-archivo-y-borrado.html), y los detalles de cada herramienta, en la documentación de [Delta Lake (`VACUUM`)](https://docs.databricks.com/aws/en/delta/vacuum) y de [Apache Iceberg (mantenimiento)](https://iceberg.apache.org/docs/latest/maintenance/). Lo que le toca al gobierno es decidir el **plazo**, nombrar al **responsable** de ejecutar el borrado y guardar la **evidencia** de que se hizo, como se explicó en el capítulo 5. Y recordar la regla del [capítulo 13](https://aaramirez.github.io/ciclo-de-vida-del-dato/13-seguridad-y-cumplimiento.html): si la ley obliga a conservar el dato, no se borra, se bloquea.

## Tiempo real y nube: datos en movimiento, multi nube y datos fuera del país

Hasta aquí los datos estaban quietos en una tabla. Cuando fluyen en **tiempo real** (*streaming*), como las lecturas de los sensores de planta de Alimentos Ejemplo, o los 230 pedidos por hora de un día normal, el gobierno cambia de forma. No hay un «cierre de la noche» donde revisar: la calidad se verifica **mientras el dato pasa**, y un error se propaga más rápido. Cómo funcionan los eventos y los temas se explica en [«Ingeniería de datos», capítulo 8](https://aaramirez.github.io/ingenieria-de-datos/08-streaming.html). Para gobernar, la pregunta es la misma: ¿quién es el dueño del flujo?, ¿qué contrato tiene?, ¿cuánto se guarda?

La **nube** agrega tres preguntas más:

- **Quién es el custodio.** Si los datos viven en la nube de un proveedor, él es el custodio técnico, pero **el dueño sigue siendo la empresa**. El contrato con el proveedor debe decir dónde se guardan los datos, quién los puede ver y qué pasa al terminar.
- **Multi nube** (*multi-cloud*). Cuando una empresa usa varios proveedores, cada uno tiene sus propios controles y su propio catálogo. El gobierno necesita **una sola vista**: un catálogo y unas etiquetas que valgan en todos, o los niveles de clasificación se vuelven distintos en cada nube.
- **Datos fuera del país.** Un centro de datos en otro país puede someter esos datos a otra ley o llevarlos a transferencias internacionales. La región tiene reglas distintas, algunas con exigencias de garantías adicionales. Las explica [«Protección de datos», capítulo 11](https://aaramirez.github.io/proteccion-de-datos/11-leyes-en-el-mundo-y-la-region.html); aquí basta con que la ubicación de los datos sea una **decisión de gobierno consultada con el área jurídica**, no un detalle del contrato con el proveedor.

> **En la práctica.** Un operador de la región pasó sus datos a un lakehouse en la nube, con la promesa de «un solo lugar para todo». A los seis meses tenía tres catálogos distintos (el de la plataforma, el de la herramienta de gobierno y una hoja con «el verdadero»), y nadie sabía en cuál se registraba una columna nueva. Se resolvió cuando el comité de gobierno eligió **un** catálogo como la fuente oficial y exigió que cada tabla de la zona de consumo tuviera dueño y etiqueta antes de publicarse. La tecnología no había cambiado: cambió la regla que obligaba a usarla. (Ejemplo genérico.)

### Práctica (en el navegador): Lee los cuatro principios en el artículo de Dehghani y ubícalos en tu empresa

No necesitas registrarte. Abre en el navegador el artículo [«Data Mesh Principles and Logical Architecture»](https://martinfowler.com/articles/data-mesh-principles.html), de Zhamak Dehghani, en el sitio de Martin Fowler (en inglés). En otra pestaña, abre la documentación pública de DataHub sobre [dominios](https://docs.datahub.com/docs/domains) y [productos de datos](https://docs.datahub.com/docs/dataproducts).

1. En el artículo, busca los títulos de los cuatro principios y copia la frase que resume cada uno.
2. En la documentación de DataHub, mira qué campos tiene un producto de datos (identificador, dominio, dueños y los activos que lo forman).
3. Compara esos campos con la ficha de «ventas diarias» del laboratorio: ¿cuáles coinciden y cuáles faltan?
4. Elige un conjunto de datos de tu área y escribe quién sería su dueño, su definición y su calidad prometida.

**Qué observar:** que los cuatro principios son de organización (dominios, productos, plataforma, reglas comunes) y no de tecnología, y que los campos de un producto en una herramienta real (dueños, dominio, activos) son los de la ficha de este capítulo. Observa también qué parte de tu ficha no podrías llenar hoy: esa es la distancia entre tus datos y un producto de datos.

La idea clave: **La arquitectura cambia dónde viven los datos, pero no quién responde por ellos: el gobierno se diseña junto con la plataforma.**

### Pruébate

- **¿Por qué un lago no es en sí un pantano?**
  Respuesta: Porque el pantano aparece cuando faltan catálogo, dueños y plazos de retención, y eso puede pasar en cualquier arquitectura. Un lago con dueño nombrado, catálogo y plazos es un lago gobernado.
- **¿Cuáles son los cuatro principios de la malla de datos de Dehghani?**
  Respuesta: Propiedad y arquitectura descentralizadas por dominio, datos como producto, infraestructura de autoservicio como plataforma y gobernanza computacional federada.
- **¿Qué necesita una tabla para ser un producto de datos?**
  Respuesta: Un dueño con nombre, una definición, una calidad prometida y un plazo de actualización, atados por un contrato de datos.
- **¿Por qué `cliente` no debería publicarse hoy como producto con una promesa del 98 %?**
  Respuesta: Porque su promedio es 92,3 % (rojo) en el tablero de noviembre: prometería lo que hoy no cumple. Primero hay que corregir las causas, como se vio en el capítulo 10.
- **Un cliente pide borrar sus datos y la tabla es de un lakehouse con versiones. ¿Basta con un DELETE?**
  Respuesta: No: el DELETE hace que la fila deje de verse, pero sigue en los archivos de las versiones anteriores. Hacen falta la compactación y la limpieza de versiones viejas, y además tratar aparte la zona cruda, las copias y los informes.
- **¿Quién es el dueño de los datos que viven en la nube de un proveedor?**
  Respuesta: La empresa. El proveedor es el custodio técnico, y el contrato debe decir dónde están los datos, quién los puede ver y qué pasa al terminar.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el **formato Parquet** y por qué Delta Lake e Iceberg lo usan para guardar los datos?
   Pista: busca «Apache Parquet formato columnar para qué sirve».
2. ¿Qué es la **compactación** de una tabla Delta o Iceberg y por qué cambia el costo y la velocidad de las consultas?
   Pista: busca «delta lake optimize small files compaction».
3. ¿Qué diferencia hay entre **soberanía de datos** y **residencia de datos**?
   Pista: busca «data sovereignty vs data residency».
4. ¿Qué es un **esquema** (*schema*) de una tabla y qué pasa cuando un productor lo cambia sin avisar?
   Pista: busca «schema evolution breaking change data contract».
5. ¿Qué significa **ACID** en una tabla de lakehouse y qué garantiza cuando dos procesos escriben a la vez?
   Pista: busca «ACID transactions delta lake iceberg».

### Para saber más

- [Zhamak Dehghani: principios de la malla de datos y arquitectura lógica (inglés)](https://martinfowler.com/articles/data-mesh-principles.html) · fuente original
- [Zhamak Dehghani: de un monolito de datos a una malla de datos (inglés)](https://martinfowler.com/articles/data-monolith-to-mesh.html) · fuente original
- [DataHub: dominios (inglés)](https://docs.datahub.com/docs/domains) · ejemplo de herramienta
- [DataHub: productos de datos (inglés)](https://docs.datahub.com/docs/dataproducts) · ejemplo de herramienta
- [Open Data Contract Standard, del proyecto Bitol (inglés)](https://bitol-io.github.io/open-data-contract-standard/latest/) · estándar abierto
- [dbt: contratos de modelo (inglés)](https://docs.getdbt.com/docs/mesh/govern/model-contracts) · ejemplo de herramienta
- [Delta Lake: VACUUM en la documentación de Databricks (inglés)](https://docs.databricks.com/aws/en/delta/vacuum) · referencia
- [Apache Iceberg: mantenimiento de tablas (inglés)](https://iceberg.apache.org/docs/latest/maintenance/) · referencia
- [«Ingeniería de datos»: retención, archivo y borrado](https://aaramirez.github.io/ingenieria-de-datos/11-retencion-archivo-y-borrado.html) · curso hermano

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
