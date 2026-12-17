---
titulo: "Creación y almacenamiento: lo que se decide cuando el dato nace"
curso: "Ciclo de vida y gobierno del dato: de la captura a la eliminación"
posicion: "Capítulo 03 de 16"
url: https://aaramirez.github.io/ciclo-de-vida-del-dato/03-capturar-y-almacenar.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
