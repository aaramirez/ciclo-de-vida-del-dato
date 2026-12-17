---
titulo: "Archivo, retención y eliminación segura: el final del ciclo"
curso: "Ciclo de vida y gobierno del dato: de la captura a la eliminación"
posicion: "Capítulo 05 de 16"
url: https://aaramirez.github.io/ciclo-de-vida-del-dato/05-archivo-retencion-eliminacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
