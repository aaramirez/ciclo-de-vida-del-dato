---
titulo: "Modelos de madurez y cómo se arranca un programa de gobierno"
curso: "Ciclo de vida y gobierno del dato: de la captura a la eliminación"
posicion: "Capítulo 08 de 16"
url: https://aaramirez.github.io/ciclo-de-vida-del-dato/08-madurez-y-arranque.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
