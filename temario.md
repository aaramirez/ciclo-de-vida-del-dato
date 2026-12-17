---
titulo: "Tabla de contenido"
curso: "Ciclo de vida y gobierno del dato: de la captura a la eliminación"
url: https://aaramirez.github.io/ciclo-de-vida-del-dato/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
