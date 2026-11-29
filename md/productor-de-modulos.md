# Productor de Módulos

## Qué es y para qué sirve

Este texto es el procedimiento que produce los módulos del hotel. Un **módulo** es un texto del hotel que fija por escrito una regla o cómo se hace un trabajo, para que la regla se cumpla y el trabajo salga igual cada vez sin depender de la memoria de nadie, persona o máquina. El **hotel** es el sitio de Osmancito, el autor de las páginas: el conjunto de páginas publicadas bajo la dirección `https://osmancitov.github.io`. Un **repositorio** es una carpeta que guarda archivos y el historial de sus cambios; las páginas del hotel se guardan en repositorios. Todo documento de la carpeta `md`, que guarda textos con marcas simples, es un módulo: no hay dos clases de documentos, una de conceptos y otra de procedimientos. Dominio Cero, Documento Ejemplar, el Núcleo y este mismo Productor son módulos y pasan por este procedimiento igual que los demás. Qué documentos cumple cada módulo lo fija el Núcleo en «Qué cumple cada módulo». Los módulos viven como archivos de texto con marcas simples en la carpeta `md` del repositorio `osmancitov.github.io`, el repositorio principal del hotel.

Cuando una manera de trabajar no está escrita, vive solo en la memoria de quien la ejecuta. La memoria se olvida, no se puede comprobar y no pasa intacta de una cabeza a otra. El módulo la sustituye por un texto: el método queda escrito una sola vez, en un solo lugar, y cualquiera puede leerlo, ejecutarlo y revisarlo. Así las reglas de cada trabajo dejan de estar dispersas: las que pertenecen a un trabajo viven en su módulo.

Todo módulo se escribe en **dominio cero**: cada palabra tiene el significado que le da el diccionario de la lengua, o el que el texto le da en su primera aparición, y cada idea que hace falta para entenderlo se explica antes de usarla, como fija el Dominio Cero, de modo que alguien sin conocimiento previo ni memoria lo entienda.

Las ideas de escritura de este módulo se adaptan de ASD-STE100, un estándar que fija un inglés técnico simplificado para la documentación: una palabra por significado, instrucciones claras, frases que se entienden, explicación por temas. Aquí llegan adaptadas al hotel y al castellano, sin su diccionario ni sus cifras.

Un módulo que fija cómo se escriben los módulos tiene que leerse como un módulo y pasar sus propias reglas: este texto se somete a la revisión que manda, y la presentación del **borrador**, la versión que todavía no entra al repositorio, dice qué encontró esa revisión.

## Cuándo nace un módulo

Un módulo nace cuando una manera de trabajar no debería seguir viviendo solo en la memoria, porque el trabajo se repite y conviene que salga igual cada vez. La decisión de crearlo es de Osmancito: el módulo fija lo que él ya decidió, y lo que está en duda se anota como pregunta para él, nunca como regla. Ningún módulo se escribe por escribir.

## Cómo se escribe

### Una palabra, un significado

1. Cada **término** del texto, es decir, cada palabra o frase que el texto usa con un significado propio, se define la primera vez que aparece y conserva ese significado hasta el final.
2. El mismo asunto lleva siempre el mismo nombre: no se le cambia la palabra a mitad del texto por variedad.
3. Los nombres se escogen cortos y claros. Las palabras raras, las regionales y las de oficio solo entran si el texto las define.
4. Cada palabra trabaja en la categoría en que se definió: lo que se definió como nombre no sale después haciendo de verbo.

### Frases que se entienden a la primera

1. Las frases son cortas y completas: no se les quitan palabras para que parezcan más breves.
2. Cada frase dice quién hace qué, sin que haya que adivinar a qué se refiere una palabra.
3. Cuando varios puntos se juntan, se abre una lista vertical, donde cada punto baja a su propia línea, en vez de una frase larga.
4. Lo que se decidió escribir de una manera se escribe siempre de esa manera: el estilo no cambia dentro del mismo texto.
5. La medida de una frase es que se entienda a la primera. El hotel no fija un número de palabras por frase: el límite es la claridad, no una cifra.

### Los pasos de un procedimiento

1. Los pasos van numerados y en el orden en que se ejecutan.
2. Cada paso manda una sola acción. Si una frase esconde varias, se parte.
3. Si un paso exige saber algo antes, ese algo se dice primero y el mandato después.
4. Las notas informan, no mandan: una explicación no esconde una instrucción.

### Explicar por temas

1. La información se da de a poco: primero lo que hay que saber, después lo que se hace con eso.
2. Cada sección trata un solo tema y cada párrafo una sola idea.
3. Nada se usa antes de explicarse: lo que una línea necesita para entenderse lo dijo una línea anterior.

## La forma de un módulo

1. **El nombre** del módulo, como título, en la primera línea, sin nada delante: ni fecha ni otra marca. Es un nombre propio que dice lo que el procedimiento hace, como «Productor de Módulos» dice lo que hace este. El archivo lleva el mismo nombre en minúsculas, sin acentos y con guiones, y la terminación `.md`, como `productor-de-modulos.md`.
2. **«Qué es y para qué sirve»**: qué hace el procedimiento y para qué existe, dicho desde la primera frase: la sección abre explicando el tema del módulo, no definiendo otros términos. Lo que haga falta explicar antes para entenderla va en una sección de definiciones previa, o se define donde cada término aparece por primera vez, como manda el Dominio Cero.
3. **«Cuándo»**: cuándo se aplica el módulo, sea una hora fija, un hecho que lo dispara o el tipo de texto o trabajo que lo exige. Si cabe en una frase, puede ir dentro de «Qué es y para qué sirve».
4. **El cuerpo**: el procedimiento en pasos o las reglas ordenadas por temas.
5. **«Revisión antes de entregar»**, si el módulo produce entregas (un texto, una página, una imagen, un mensaje) o fija una forma que se comprueba sobre un texto: la lista de comprobaciones que cada entrega tiene que pasar. Un módulo que fija una forma, como el Documento Ejemplar o el Núcleo, puede llamar a esta parte «Su propio examen», porque en él la comprobación es que su propio texto cumpla la forma.
6. **«Publicar»**, si el trabajo termina en páginas: las reglas comunes de publicación del hotel.
7. **Solo lo vigente**: el módulo describe únicamente el funcionamiento que rige hoy, con los cambios recientes ya incorporados, de modo que se pueda reconstruir desde cero lo que existe sin pasar por etapas anteriores. No exige una sección de cambios: lo retirado se elimina del texto y su historia queda en el historial de Git.

**Al actualizar un módulo.** Se incorporan los cambios recientes y se retiran las instrucciones, descripciones y referencias que hayan quedado obsoletas, incluidos los nombres, rutas y ejemplos de un modo de trabajar abandonado. Lo mismo se hace con el código, los archivos y los recursos que ese módulo gobierna y que ya no se usan: antes de retirarlos se comprueba que nada vigente dependa de ellos, y se retiran juntos con su documentación.

La forma sirve al método, no al revés: un módulo lleva las partes que su trabajo necesita y ninguna más. Una parte con otro nombre cumple la forma si hace lo que la forma pide; solo se corrige un módulo cuando no lo hace, no por el nombre de sus encabezados.

## Cuándo se revisa un módulo ya escrito

1. Un módulo se revisa con este Productor cuando se corrige, porque la corrección abre este documento.
2. Cuando cambia este Productor, el Dominio Cero, el Documento Ejemplar o el Núcleo, se revisa cada módulo de la lista del Núcleo contra el cambio, como el Núcleo fija en «Qué cumple cada módulo».
3. Lo que no cumple se corrige. Lo que no se puede corregir sin decidir algo que no está escrito se anota como pregunta para Osmancito.

## Lo que este módulo no hace

1. No traslada al castellano el diccionario ni la gramática de un estándar escrito para el inglés: toma sus ideas, no sus letras. Las cifras del estándar, como el número de palabras por frase o de frases por párrafo, son medidas del inglés técnico, no leyes del hotel.
2. No uniforma la prosa. El hotel también escribe por gusto, y esa escritura se puede revisar en claridad sin aplanar su voz.
3. No convierte dudas en reglas. Lo que todavía se discute se anota como pregunta para Osmancito y espera su respuesta fuera del módulo.

## Revisión antes de entregar

Antes de presentarse, el borrador pasa esta revisión entera, con el texto a la vista:

1. **Dominio cero.** Cada palabra tiene el significado del diccionario o una definición en su primera aparición; ningún nombre queda suelto.
2. **Un significado por término.** Cada término se usa siempre con el mismo significado y con el mismo nombre.
3. **Pasos de una acción.** Cada paso manda una sola acción y los pasos van en el orden en que se ejecutan.
4. **Temas separados.** Cada sección trata un solo tema.
5. **Orden de la explicación.** Nada se usa antes de explicarse.
6. **Autocumplimiento.** El módulo pasa sus propias reglas, comprobadas contra el texto regla por regla, no solo declaradas.
7. **Documento ejemplar.** Si el módulo describe una forma de hacer algo, él mismo es un ejemplo de esa forma: las reglas que enuncia también lo gobiernan.
8. **Estilo.** El texto pasa la «Revisión antes de entregar» de Elementos de Estilo, como el Núcleo manda a todo módulo.
9. **Lectura en frío.** Se lee entero como el lector cero y se sigue su procedimiento sin usar nada que el texto no diga.

La revisión dice qué encontró y qué se corrigió.

## Incorporar

1. Se presenta el borrador a Osmancito. Él decide si el módulo entra, si se ajusta o si se prueba primero en un solo trabajo, comparando el antes y el después.
2. Lo que entra queda instituido y se cumple.
3. Lo que sigue en duda queda fuera, anotado como pregunta para él.
4. El módulo vive como un solo archivo de texto con marcas simples en la carpeta `md`. A diferencia de las páginas que el hotel publica, que llevan dos archivos gemelos que dicen lo mismo y cambian siempre juntos, el módulo no lleva página gemela.

## Cambios

8 de noviembre de 2026: la forma deja de exigir la declaración fija del lector cero como apertura de todo módulo; «Qué es y para qué sirve» pasa a ser la segunda parte de la forma y manda abrir con el tema del módulo, con las definiciones previas en una sección propia o en la primera aparición de cada término. El sitio pasa a llamarse «el hotel» en lugar de «la casa». A pedido de Osmancito.

1 de noviembre de 2026: la firma de los commits deja de repetirse aquí; la regla queda una sola vez en el hotel, en el Núcleo. A pedido de Osmancito.

30 de octubre de 2026: la definición de dominio cero que da este módulo sigue la del Dominio Cero, que ahora incluye las ideas necesarias además de las palabras. No cambia ninguna regla de este módulo. A pedido de Osmancito.

30 de octubre de 2026: la revisión incluye Elementos de Estilo, que el Núcleo exige al texto de todo módulo. A pedido de Osmancito.

30 de octubre de 2026: todo documento de la carpeta `md` pasa a ser un módulo, el Núcleo, el Dominio Cero y el Documento Ejemplar incluidos; se define el módulo como regla o trabajo escrito. La forma exige el título sin fecha delante, la declaración del lector cero nombra «este texto» en lugar de «este procedimiento», y «Cuándo» y «Revisión antes de entregar» alcanzan a los módulos que fijan una regla o una forma. Un encabezado con otro nombre que cumple la misma función no se corrige. Se añade cuándo se revisa un módulo ya escrito. A pedido de Osmancito.

30 de octubre de 2026: explica que la carpeta `md` guarda textos con marcas simples. A pedido de Osmancito.
