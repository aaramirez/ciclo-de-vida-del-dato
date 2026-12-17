---
titulo: "Roles, políticas y estándares: dueño, custodio, steward y comité"
curso: "Ciclo de vida y gobierno del dato: de la captura a la eliminación"
posicion: "Capítulo 07 de 16"
url: https://aaramirez.github.io/ciclo-de-vida-del-dato/07-roles-y-politicas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
