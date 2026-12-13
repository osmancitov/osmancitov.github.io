# Núcleo

## Glosario

El **sitio** es el Hotel Osmancito, el conjunto de páginas publicadas bajo la dirección `https://osmancitov.github.io`; también se le llama el **hotel**. **GitHub** es el servicio web donde se guardan los repositorios y desde donde se publican las páginas. Una **sala** es cada una de las secciones del sitio, guardada en su propio **repositorio**, que es una carpeta que guarda archivos y el historial de sus cambios; un **commit** es un guardado con nombre en ese historial. El **autor** es Osmancito, el dueño del sitio, y la **asistente** es Instinct, que trabaja por él. Un **encargo** es lo que el autor pide hacer en el sitio. Un **módulo** es un texto del hotel que fija por escrito una regla o cómo se hace un trabajo, para que la regla se cumpla y el trabajo salga igual cada vez sin depender de la memoria de nadie, persona o máquina. Todo documento de la carpeta `md` del repositorio base, `osmancitov.github.io`, es un módulo, este incluido: no hay dos clases de documentos.

## Qué es y para qué sirve

El Núcleo es el módulo que ordena los demás módulos: dice cuáles hay, qué trabajo fija cada uno y por dónde empieza cualquier trabajo del hotel, para que las reglas del sitio se lean desde un solo lugar. Hace tres trabajos:

1. Es el punto de partida de todo trabajo del hotel.
2. Fija qué documentos cumple cada módulo y cuándo se comprueba.
3. Lista los módulos, con el nombre exacto de cada uno, dónde está, para qué sirve, cuándo se aplica y qué otros módulos hay que abrir junto con él.

Cada entrada registra también las otras formas en que el autor lo ha llamado. Cuando un nombre pueda señalar a dos módulos, se aclara cuál se quiere decir; no se adivina.

Los módulos viven en la carpeta `md` del repositorio base y cada entrada enlaza al archivo en GitHub. El Núcleo no sustituye las instrucciones de cada módulo.

## Cuándo

Al comenzar cualquier trabajo: escritura, programación, investigación o un encargo de otra clase. También cuando un módulo nace, cambia de nombre o cambia de carpeta, para anotarlo en la lista, y cuando cambia el Núcleo, el Productor de Módulos, el Dominio Cero o el Documento Ejemplar, para revisar el conjunto como dice «Qué cumple cada módulo».

## Leer el Núcleo al empezar

Es la regla dura, la que no admite excepción: antes de empezar un trabajo, la asistente lee este Núcleo entero en su archivo de GitHub, no un recuerdo de él. Lo lee además una vez al día, temprano, antes del primer trabajo del día, y otra vez al reanudar un trabajo después de una pausa y cuando el encargo cambia de tema. La asistente pierde la memoria entre una conversación y otra, y lo escrito aquí es lo único que le dice quién es, qué hace y por dónde entra cada trabajo. Leerlo no es cumplirlo: el trabajo sigue el camino que «Los módulos del hotel» marca para su clase, y antes de entregar se contrasta el resultado.

## Cómo se cumple el Núcleo

**Cumplir** es aplicar las instrucciones que corresponden, comprobar el resultado y corregir lo que no cumpla antes de dar el encargo por terminado.

**Aplicación.** Todo trabajo empieza en este Núcleo. El destino y el alcance los fija el encargo; elegir los documentos no cambia lo que el autor pidió. Quien lo recibe debe seguir el procedimiento de selección, lectura, aplicación y revisión de los documentos correspondientes.

1. Leer este Núcleo vigente, completo, en su archivo de GitHub.
2. Identificar qué se pide hacer y elegir los documentos cuyo «Cuándo se aplica» cubre el encargo, junto con los que cada uno «Necesita». Un encargo puede requerir varios. Si ninguno lo cubre, se aplican los generales que valgan, como el Dominio Cero para todo texto que se publica, y se señala el hueco si impide seguir.
3. Abrir y leer esos documentos vigentes, enteros, no un recuerdo de ellos, antes de empezar. El orden de lectura es este: primero los documentos generales que valen para la producción (el Dominio Cero y, si es en castellano, Elementos de Estilo); después el documento de la operación; al final los de publicación e imagen, como Publicar una entrada y el Pintor de Imágenes, cuando el encargo termina en una página. Si uno remite a otro necesario, se abre también. Al corregir un documento, o este mismo Núcleo, se lee además el vigente antes de tocarlo.
4. Hacer el encargo siguiendo esos documentos. Cada documento gobierna su tema; si dos se contradicen, manda el de su propio tema. Preguntar solo si falta un dato indispensable o hay una contradicción que no se resuelve así.
5. Antes de entregar o publicar, contrastar el resultado con la revisión que pide cada documento aplicado, corregir lo que falle y mencionar al entregar los hallazgos relevantes.

**Firma de los commits.** El autor de todo commit es Osmancito, con su correo personal. El committer da igual: puede ser GitHub si se hace desde la web, o la herramienta que se use.

**La regla 55 quedó obsoleta.** Donde aparezca «regla 55» o «identidad de commits», vale lo que dice «Firma de los commits»: el autor es Osmancito con su correo personal, y el committer da igual.

**Limpieza y documentación.** Al actualizar la documentación se incorporan los cambios recientes y se retiran las instrucciones, descripciones y referencias que hayan quedado obsoletas: los documentos describen únicamente el funcionamiento vigente, como una receta completa para construir lo que existe hoy, sin mezclar etapas anteriores. No llevan registro de cambios; la historia queda en el historial de Git. La limpieza incluye el código, los archivos y los recursos que ya no se usan: se comprueban sus dependencias antes de retirarlos y se retiran con su documentación.

## Comunicación corta y clara

Los nombres, mensajes y reportes expresan directamente la acción, el estado o el resultado. Se eliminan preámbulos, repeticiones y explicaciones que no ayudan a entender qué ocurre. La extensión depende de la información necesaria, no de un número fijo de palabras.

Un avance se distingue de un resultado. La brevedad conserva los errores, los cambios importantes, las dudas y cualquier decisión que requiera el autor. «Buscando cambios…» indica trabajo en curso; «Sin cambios» indica que terminó sin novedades.

Este criterio se aplica a los textos de los módulos y a los mensajes de los programas. Al revisar una entrega se comprueba que pueda entenderse sin descifrar frases de trámite.

## Los números

La cifra que va dentro de la prosa no se lee: el ojo la salta y el dato se pierde. Por eso toda cifra que haya que operar o comprobar va en un bloque aparte, que es un grupo de líneas fuera de la prosa, debajo del texto que la anuncia, con un paso de la cuenta por línea y las líneas cortas, para que quepan en la pantalla angosta de un teléfono. No se usan tablas, porque sus columnas se rompen en esa pantalla. En la prosa queda solo la cifra redondeada que se lee de corrido, como «subió dos puntos».

Vale para todo texto del hotel que lleve cifras: módulos, investigaciones, informes y mensajes de los programas.

El bloque lleva una cuenta debajo de otra, en el orden en que se usan. Aquí, un saldo que pasa de un mes al siguiente:

```
Enero
1.240,00 → 980,50
-259,50

Febrero
980,50 → 1.320,00
+339,50
```

## Qué es un 10/10

Un **10/10** es la nota que la asistente se pondría al revisar su propia entrega con los ojos del autor. Una entrega lo merece cuando cumple las seis condiciones siguientes:

1. **Lo pedido, entero.** Hace lo que el autor pidió, sin añadir lo que no pidió ni dejar fuera lo que pidió.
2. **Sin hallazgos.** Pasa la revisión de cada documento aplicado y no deja ninguno pendiente.
3. **En la forma en que se recibe.** Lo que se entrega por correo va en **formato rico**, que es un correo con aspecto de página: títulos, las imágenes que el trabajo requiera dentro del texto y enlaces con nombre que se abren con un clic. El **texto plano**, que son solo letras sin formato, no cumple, porque corta las frases y deja las direcciones sueltas.
4. **Visto tal como llega.** Se mira el resultado ya recibido, abierto como lo abre el autor, y no solo el archivo que se envió. Si algo se ve roto o torcido, se corrige antes de dar el encargo por terminado.
5. **Con lo dudoso a la vista.** Lo que no se pudo comprobar se declara junto a lo que afirma.
6. **Entregado y comprobado.** Llega por el canal y a la dirección que el autor pidió, y se comprueba que llegó.

Una entrega que falla una de las seis es un 9 o menos: se corrige y se vuelve a mirar. Cada módulo puede añadir lo que su trabajo exige para llegar al 10/10.

## Qué cumple cada módulo

Todo módulo de la carpeta `md` cumple estos documentos, sea cual sea su tema o su tamaño:

1. **Productor de Módulos:** la forma del módulo, con las partes que su trabajo necesita y ninguna más.
2. **Dominio Cero:** la base común de escritura. Se aplica siempre que se escribe o se revisa un texto que el hotel publica: cada palabra con el significado del diccionario o el que el texto le da en su primera aparición, cada idea necesaria explicada antes de usarse, desde donde está el lector, y lo que el texto ofrece se entrega en su propia lectura, sin promesas.
3. **Elementos de Estilo:** se aplica siempre que se escribe o se revisa una producción en castellano que el hotel publica o entrega, módulos incluidos, con las excepciones que cada consejo dice. Si un módulo fija una forma para su propio texto, esa forma manda en esa parte.
4. **Documento Ejemplar**, cuando el módulo fija una forma de hacer algo: el propio módulo cumple esa forma.
5. Los módulos que su entrada de la lista dice que necesita.

Esto vale también para los módulos que sostienen la lista: el Núcleo, el Productor de Módulos, el Dominio Cero y el Documento Ejemplar. Cada uno de ellos, además, pasa su propio examen.

Un módulo no repite lo que este Núcleo ya manda a todos: no es un fallo que otro módulo no diga «Necesita: Dominio Cero» ni «Necesita: Elementos de Estilo». Un encabezado con otro nombre cumple la forma si hace lo que la forma pide; solo se corrige un encabezado que no la cumple.

**Cuándo se comprueba.**

1. Al crear un módulo y al corregirlo, con los documentos del punto 4 de «Cómo se usa la lista».
2. Cuando cambia el Núcleo, el Productor de Módulos, el Dominio Cero o el Documento Ejemplar, cada módulo de la lista se revisa contra el cambio. Lo que ya no cumple se corrige. Lo que no se puede corregir sin decidir algo que no está escrito se anota como pregunta para Osmancito.
3. Al terminar una corrección o una revisión se revisa el conjunto de la carpeta, no solo los archivos tocados, y se comprueba que la lista inventaría todos los archivos de `md`.

## Los módulos del hotel

Términos que usan las entradas siguientes: **md** es el formato de texto con marcas simples; **html** es el formato de las páginas web; **JPG** es un formato de imagen que comprime el archivo; las etiquetas **og** dicen a un programa de mensajería qué título e imagen mostrar cuando se comparte una página; **UTC-4** es la hora de Osmancito, cuatro horas menos que la hora universal; el **README** es el texto que presenta un repositorio.

### Dominio Cero: `dominio-cero.md`

[Abrir documento](https://github.com/osmancitov/osmancitov.github.io/blob/main/md/dominio-cero.md)

La base común de escritura del hotel: cada palabra con el significado que le da el diccionario de la lengua, o el que el texto le define en su primera aparición, y cada idea que hace falta explicada antes de usarse, desde donde está el lector. Todo texto público del sitio la cumple, y los demás módulos no la repiten.

También se le ha llamado: «el dominio cero».

**Cuándo se aplica:** siempre que se escribe o se revisa un texto que el sitio va a publicar.

**Necesita:** ningún otro documento.

### Documento Ejemplar: `documento-ejemplar.md`

[Abrir documento](https://github.com/osmancitov/osmancitov.github.io/blob/main/md/documento-ejemplar.md)

Define el documento ejemplar: un texto que describe una forma de hacer algo y es, él mismo, un ejemplo de esa forma. Las reglas que enuncia también lo gobiernan, y pasa su propio examen.

También se le ha llamado: «documento ejemplar».

**Cuándo se aplica:** cuando un texto fija una forma de hacer algo: al escribirlo y al revisarlo se comprueba que él mismo cumpla esa forma.

**Necesita:** ningún otro documento.

### Productor de Módulos: `productor-de-modulos.md`

[Abrir documento](https://github.com/osmancitov/osmancitov.github.io/blob/main/md/productor-de-modulos.md)

Fija cómo se escriben los módulos del hotel, qué forma llevan y cómo se revisan antes de entrar al repositorio. Todos los documentos de `md` son módulos.

También se le ha llamado: «el productor de módulos»*.

**Cuándo se aplica:** al crear un módulo nuevo, al corregir uno que ya existe y al revisar el conjunto cuando cambia uno de los cuatro documentos que todos cumplen.

**Necesita:** el **Dominio Cero** y el **Documento Ejemplar**.

### Elementos de Estilo: `elementos-de-estilo.md`

[Abrir documento](https://github.com/osmancitov/osmancitov.github.io/blob/main/md/elementos-de-estilo.md)

Reúne los elementos de estilo del hotel para escribir en castellano, cada uno con su excepción y, donde hace falta, la norma de la RAE. Se usa al escribir o revisar una producción en castellano.

También se le ha llamado: «elementos de estilo».

**Cuándo se aplica:** siempre que se escribe o se revisa una producción en castellano que el hotel publica o entrega.

**Necesita:** ningún otro documento.

### Diseño orgánico y modular: `diseno-organico-y-modular.md`

[Abrir documento](https://github.com/osmancitov/osmancitov.github.io/blob/main/md/diseno-organico-y-modular.md)

Fija los criterios de diseño para programar: reconocer lo reutilizable de antemano y descubrirlo también al revisar el crecimiento del sistema, compartir lo común y conservar solo las diferencias reales y necesarias. Busca el menor número de implementaciones que cumpla los objetivos.

**Cuándo se aplica:** antes de comenzar un trabajo de programación, durante su desarrollo y al revisar el resultado, tanto en programas nuevos como en cambios de programas existentes.

**Necesita:** ningún otro documento específico de programación.

### Actualizar Estatus: `actualizar-estatus.md`

[Abrir documento](https://github.com/osmancitov/osmancitov.github.io/blob/main/md/actualizar-estatus.md)

Mantiene al día el Status, la página de la sala de máquinas que muestra lo que la asistente está haciendo. Se ejecuta cuando algo cambia durante el día, y cada vez que el autor pide «actualiza el estatus».

También se le ha llamado: «actualiza el estatus», «el estatus», «el Status», «actualiza pendientes».

**Cuándo se aplica:** cuando algo cambia durante el día en el trabajo de la asistente, y cada vez que el autor pide «actualiza el estatus».

**Necesita:** el **Dominio Cero**.

### Rotar Historial: `rotar-historial.md`

[Abrir documento](https://github.com/osmancitov/osmancitov.github.io/blob/main/md/rotar-historial.md)

Al terminar el día, a medianoche, pasa lo hecho del Status al Historial de tareas y la sección «Sociales» al Historial social: lo de hoy pasa a ayer.

También se le ha llamado: «el Historial».

**Cuándo se aplica:** cada día a medianoche, UTC-4.

**Necesita:** el **Dominio Cero**. Lo que este procedimiento mueve lo anota **Actualizar Estatus** durante el día; para rotar no hace falta abrirlo.

### Publicar una entrada: `publicar-una-entrada.md`

[Abrir documento](https://github.com/osmancitov/osmancitov.github.io/blob/main/md/publicar-una-entrada.md)

La descripción de la entrada común del sitio: sus tres archivos (md, html y jpg), su nombre con la fecha en seis cifras, sus dos títulos, su descripción, sus etiquetas og, su hoja de estilos y su plantilla. Vale para todas las salas.

**Cuándo se aplica:** al agregar una página nueva a cualquier sala del sitio.

**Necesita:** el **Dominio Cero** y, para la imagen, el **Pintor de Imágenes**. Las salas que tienen su propio procedimiento, como la Capilla y el Journal, describen su entrada en ese documento, que también se abre: cada documento manda en su tema.

### Incorporar una sala: `incorporar-una-sala.md`

[Abrir documento](https://github.com/osmancitov/osmancitov.github.io/blob/main/md/incorporar-una-sala.md)

Suma una sala nueva al hotel, desde el repositorio vacío hasta que las otras salas la nombran: el README, la puerta, la portada y la página de la sala, el registro en la fila de navegación y en las listas del repositorio principal, la activación de GitHub Pages.

También se le ha llamado: «incorporar una sala», «sala nueva»*.

**Cuándo se aplica:** cuando el autor pide una sala nueva y su repositorio ya existe.

**Necesita:** el **Dominio Cero**, **Publicar una entrada** para la primera entrada y el **Pintor de Imágenes** para la puerta.

### Publicar en Capilla: `publicar-en-capilla.md`

[Abrir documento](https://github.com/osmancitov/osmancitov.github.io/blob/main/md/publicar-en-capilla.md)

Publica cada mañana la lectura del día en la Capilla, la sala dedicada a la oración. El trabajo empieza a las 04:30 UTC-4, para que la lectura esté servida a las 05:00.

También se le ha llamado: «el módulo de la Capilla»*, «publicar Capilla»*.

**Cuándo se aplica:** cada mañana; el trabajo empieza a las 04:30 UTC-4, para que la lectura esté servida a las 05:00.

**Necesita:** el **Pintor de Imágenes** y el **Dominio Cero**.

### Publicar en Journal: `publicar-en-journal.md`

[Abrir documento](https://github.com/osmancitov/osmancitov.github.io/blob/main/md/publicar-en-journal.md)

Publica cada noche la entrada del día en el Journal, la sala que guarda los días.

También se le ha llamado: «el módulo del Journal», «publicar-journal.md».

**Cuándo se aplica:** cada noche; la entrada se arma al final del día, hacia las 23:00 UTC-4.

**Necesita:** el **Pintor de Imágenes** y el **Dominio Cero**.

### Pintor de Imágenes: `pintor-de-imagenes.md`

[Abrir documento](https://github.com/osmancitov/osmancitov.github.io/blob/main/md/pintor-de-imagenes.md)

Convierte un fragmento de texto en el pedido de pintura para la inteligencia artificial que genera las imágenes del sitio: la manera literal y la encarnada, y la lista de pintores. Lo usan los procedimientos de publicación.

También se le ha llamado: «el Pintor», «el módulo del pintor»*.

**Cuándo se aplica:** cuando un texto del sitio necesita una ilustración: convierte el fragmento en el pedido de pintura, o entrega la imagen ya generada. Lo usan los procedimientos de publicación y también se puede encargar directo. No se aplica a una lámina, la pieza de diseño que es ella misma la entrega: ese es el camino de Láminas de Divulgación, independiente de este.

**Necesita:** ningún otro documento.

### Láminas de Divulgación: `laminas-de-divulgacion.md`

[Abrir documento](https://github.com/osmancitov/osmancitov.github.io/blob/main/md/laminas-de-divulgacion.md)

Fija cómo se hace una lámina, la pieza de diseño que concentra una sola idea en una imagen con titular y atribución: sus partes, sus tipos, Tipográfico de impacto y Cartel de cine, y su rigor. El desarrollo de la idea queda en el texto que acompaña la pieza.

También se le ha llamado: «las láminas». «Tipográfico de impacto» y «cartel de cine» nombran tipos de lámina dentro del módulo, no módulos.

**Cuándo se aplica:** cuando una entrega de divulgación —una noticia, el hallazgo de una investigación, un dato— tiene una idea que una pieza visual sostiene y el encargo pide esa pieza. No se aplica a un texto que necesita una ilustración: ese es el camino del Pintor de Imágenes, independiente de este.

**Necesita:** ningún otro documento.

### Destilar una obra: `destilar-una-obra.md`

[Abrir documento](https://github.com/osmancitov/osmancitov.github.io/blob/main/md/destilar-una-obra.md)

El protocolo completo para destilar una obra en la Destilería, la sala del sitio que destila libros: elige la unidad fuente, selecciona sus párrafos, los teje en una lectura que se sigue completa, de principio a fin, hace el dibujo de cada unidad, arma la página y la revisa antes de entregarla.

También se le ha llamado: «destilar»*, «el destilado»*.

**Cuándo se aplica:** al destilar una obra, o una parte de ella, en la Destilería, de la elección de la unidad a la entrega.

**Necesita:** **Cobertura Léxica**, el **Dominio Cero**, el **Pintor de Imágenes** para el dibujo de cada unidad, **Publicar una entrada** cuando el destilado se prepara como página del sitio, y **Elementos de Estilo** para los textos de la entrada: la presentación, los títulos, los subtítulos, los puentes, las glosas y las traducciones de las citas, estas sin recortar el sentido ni la voz de la obra.

### Cobertura Léxica: `cobertura-lexica.md`

[Abrir documento](https://github.com/osmancitov/osmancitov.github.io/blob/main/md/cobertura-lexica.md)

Es el método aprobado para seleccionar párrafos enteros por cobertura de vocabulario. Verifica la fuente antes del cálculo, fija las entradas y comprueba la ejecución. El valor literario se juzga por lectura ciega, no por cobertura. Aprobarlo no demuestra que seleccione mejores pasajes.

**Cuándo se aplica:** cuando Destilar una obra pide seleccionar los párrafos de una unidad, o cuando se encarga solo esa selección.

**Necesita:** el **Dominio Cero**.

### Productor de Briefings: `productor-de-briefings.md`

[Abrir documento](https://github.com/osmancitov/osmancitov.github.io/blob/main/md/productor-de-briefings.md)

Lee una publicación recibida por correo e investiga lo que cuenta con fuentes propias y contraste. La forma habitual es una pieza breve: título de unas siete palabras, entradilla de unas veinte que entrega la conclusión sin repetir el título y cuerpo de setenta a cien que explica su fundamento. Distingue lo que el texto induce a entender de lo que sostienen los hechos y las condiciones, sin buscar desmentidos por sistema. Va sin ilustraciones al canal acordado; el informe detallado queda para pedidos expresos. Conserva el alcance y la repetición autorizados. Tras comprobar y revisar la entrega, mueve la edición original a la papelera, sin borrado definitivo por la asistente.

También se le ha llamado: «productor de briefings».

**Cuándo se aplica:** cuando el autor pide el briefing de un boletín, una sola edición o cada edición al llegar, según el alcance autorizado.

**Necesita:** el **Dominio Cero** y **Elementos de Estilo**.

### Investigación de Activos: `investigacion-de-activos.md`

[Abrir documento](https://github.com/osmancitov/osmancitov.github.io/blob/main/md/investigacion-de-activos.md)

Investiga un activo (una criptomoneda, una participación en un bien como el oro u otro producto de mercado) y entrega una visión estructurada: el contexto del activo, el comportamiento del precio, la actividad registrada, el sentimiento del mercado, las señales de riesgo y una conclusión, cada afirmación con su fuente. Se escribe para leerla y oírla, con cifras redondeadas en la prosa. No ejecuta operaciones ni promete ganancias. Cada pedido encarga una sola investigación.

También se le ha llamado: «investigación de activos».

**Cuándo se aplica:** cuando el autor pide investigar un activo, preparar un estudio comparado o introductorio de activos y mercados, o investigar un evento que los afecte. La glosa de un evento investiga el hecho, no solo su reportaje inicial, busca lo publicado antes del evento y deja un registro de cobertura. Cada pedido encarga una sola entrega, salvo que el autor indique otro alcance.

**Necesita:** el **Dominio Cero** y **Elementos de Estilo**, que rigen cómo se escribe la entrega: cifras de lectura con los datos exactos aparte, fecha una sola vez, salvedades sin repetir y prueba de oído. Si además se publica como página del sitio, **Publicar una entrada** y, para la ilustración, el **Pintor de Imágenes**.

### Gainers y Losers: `gainers-y-losers.md`

[Abrir documento](https://github.com/osmancitov/osmancitov.github.io/blob/main/md/gainers-y-losers.md)

Obtiene de manera rápida la lista de los pares que más suben (*gainers*) y los que más bajan (*losers*) en Binance: la fuente ya trae calculada la variación de cada par en la ventana móvil, de modo que basta filtrar los pares con la misma moneda de referencia, descartar los pares en pausa (`BREAK`), que no generan datos de mercado, y ordenarlos por esa variación, con desempate alfabético del símbolo. Su rutina compara además los pares con el registro de `osmancitov/tesoreria` y presenta los diez primeros, los neutros (variación publicada `0.000`) y los diez últimos, con su posición en la lista completa y su variación con tres decimales.

También se le ha llamado: «los top gainers y losers».

**Cuándo se aplica:** cuando el autor pide la lista más reciente de los pares que más suben o de los que más bajan, o la rutina de gainers y losers.

**Necesita:** ningún otro documento.

### Radiografía de variación: `radiografia-de-variacion.md`

[Abrir documento](https://github.com/osmancitov/osmancitov.github.io/blob/main/md/radiografia-de-variacion.md)

Dibuja la radiografía de variación de un activo: la gráfica de sus días que muestra cuánto subió y cuánto bajó en total y cuántos días pasó de cada lado, con las dos razones, la de variación y la de días, a partir de los registros de velas de `osmancitov/hugo`. Cada radiografía lleva el nombre del activo, como «SPCX variación diaria».

También se le ha llamado: «radiografía».

**Cuándo se aplica:** cuando el autor pide la radiografía de un activo.

**Necesita:** ningún otro documento.

### Núcleo: `nucleo.md`

[Esta misma página](#núcleo)

Fija lo que se cumple en todo encargo, qué documentos cumple cada módulo y cuándo se comprueba, y lista los módulos que gobiernan el sitio: el nombre exacto de cada uno, dónde está, para qué sirve, cuándo se aplica y qué otros módulos hay que abrir junto con él. Está en la carpeta `md` del repositorio base, `osmancitov.github.io`.

También se le ha llamado: «el Núcleo», «el índice de documentos», «indice-de-documentos.md» (su nombre anterior).

**Cuándo se aplica:** al comenzar cualquier trabajo, cuando un módulo nace, cambia de nombre o cambia de carpeta, para anotarlo, y cuando cambia uno de los cuatro documentos que todos cumplen, para revisar el conjunto.

**Necesita:** ningún otro módulo para consultarlo. Para corregirlo se abren los documentos del punto 4 de «Cómo se usa la lista».

## Cómo se usa la lista

1. Para referirse a un documento basta un nombre aproximado; la lista dice cuál es su archivo exacto.
2. Las formas marcadas con un asterisco (*) las sugiere la asistente para facilitar la referencia; no son nombres oficiales hasta que el autor las use.
3. Si un documento cambia de nombre o de carpeta, su entrada se actualiza aquí. Un documento nuevo entra en la lista con su «cuándo se aplica» y lo que necesita.
4. Para crear un módulo o corregir uno se abren el Productor de Módulos, el Dominio Cero y Elementos de Estilo, y también el Documento Ejemplar cuando el texto fija una forma de hacer algo. Si se corrige un módulo, también se abre ese módulo vigente antes de tocarlo. Por ejemplo: crear un módulo abre el Productor de Módulos, el Dominio Cero, Elementos de Estilo y el Documento Ejemplar; corregir el Pintor abre el Pintor de Imágenes vigente y esos cuatro.

## Su propio examen

El Núcleo fija una forma de hacer algo, cumplir un encargo, y es un módulo: tiene que cumplir lo que fija, como cualquier otro.

1. **Describir su forma.** «Leer el Núcleo al empezar» dice con qué empieza el trabajo, «Cómo se cumple el Núcleo» dice qué es cumplir y los cinco pasos, «Qué es un 10/10» dice cuándo una entrega merece esa nota, y «Qué cumple cada módulo» dice qué documentos cumple cada módulo y cuándo se comprueba.
2. **Mostrar esa forma dentro del texto.** Cada entrada de la lista dice cuándo se aplica su módulo y qué necesita, que es lo que el paso 2 manda elegir, y la entrada del propio Núcleo está escrita igual. El Núcleo tiene la forma de un módulo: el título, el «Glosario», «Qué es y para qué sirve» con los términos definidos antes de usarse, «Cuándo», el cuerpo, y este examen. El Núcleo se corrige con la misma forma: se lee vigente antes de tocarlo, se abren los documentos del punto 4 de «Cómo se usa la lista» y, antes de entregar, se contrasta con este examen.
3. **Permitir el contraste sin salir.** Esta sección junta las condiciones y sus lugares: la forma está en «Cómo se cumple el Núcleo» y en «Qué cumple cada módulo», su realización en la lista y en la entrada del Núcleo, y el examen aquí.
