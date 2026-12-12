# Publicar en Capilla

## Qué es y para qué sirve

Es el procedimiento que publica cada mañana la lectura del día en la Capilla. La **Capilla** es la sala del sitio dedicada a la oración. El **sitio**, también llamado el **hotel**, es el conjunto de páginas publicadas bajo la dirección `https://osmancitov.github.io`; una **sala** es cada una de sus secciones, guardada en su propio **repositorio**, que es una carpeta que guarda archivos y el historial de sus cambios. El repositorio de la Capilla se llama `capilla`. El **README** es el texto que presenta un repositorio. La **asistente** es Instinct, que escribe la lectura por Osmancito, el autor.

El trabajo empieza a las 04:30 UTC-4, para que la lectura esté servida a las 05:00. UTC-4 es cuatro horas detrás del tiempo universal coordinado.

## La fuente

Las lecturas se toman de la página que la Conferencia de los Obispos Católicos de los Estados Unidos publica cada día en castellano. Su dirección se arma con la fecha: `https://bible.usccb.org/es/bible/lecturas/`, seguida del mes, el día y el año con dos cifras cada uno, y terminada en `.cfm`. La del 23 de octubre de 2026 es `https://bible.usccb.org/es/bible/lecturas/102326.cfm`. Las celebraciones del día se comprueban en la página del calendario de esa misma fuente: `https://bible.usccb.org/es/readings/calendar`.

## La entrada

La **entrada** es la pieza que se publica cada día. Lleva sus partes en este orden:

1. **La fecha legible**, sola en la primera línea: «23 de octubre de 2026».
2. **El saludo de apertura**: «¡Buenos días!», en cursiva.
3. **El título**, tomado de la enseñanza del día.
4. **La antífona**: una cita breve de la Biblia, elegida de las lecturas del día y con su fuente verificada, que abre la entrada. Las antífonas se numeran en corrido, desde el 1, a lo largo de los días: el número va solo, en negrita, sobre la cita. La cita va en un **bloque de cita**, que en el texto plano son las líneas que empiezan con el signo `>`, y debajo solo su referencia con un enlace a la fuente: «Lucas 12,56. Fuente». Sin traducción, sin editorial y sin repetir el nombre del libro.
5. **El texto del día**: 75 palabras de prosa lírica, en presente de subjuntivo, primera persona del plural, sin encabezados ni introducción. Captura la enseñanza central del día integrando todas las lecturas, sin jerga religiosa.
6. **Los dos dibujos del texto del día**: uno literal, que muestra la escena que el texto dice, y uno encarnado, que hace visible su idea. Cada dibujo lleva debajo su nota de **lo sembrado**: los detalles puestos a propósito en la imagen, para el lector que mira despacio. La nota va justo debajo de su imagen, sin encabezado, y nombra solo lo que se sembró con intención: si un perro o un gato son ambientación, no se les arruina la fiesta a quien quiera verles un significado.
7. **El saludo del día**: «¡Feliz viernes 23 de octubre!», con el día de la semana, en negrita y cursiva, seguido de 😊🙋‍♂.
8. **Las memorias del día**. Una **memoria** es la celebración de un santo, y la **memoria opcional** es la que ese día puede celebrarse o no. Una fiesta del día, como la de una virgen o un santo de celebración obligatoria, lleva su propio texto del mismo modo y saluda «¡Feliz día de …!». Se cubren, además, todas las memorias opcionales del día, cada una con: su encabezado con el nombre y el título del santo («San Juan de Capistrano, presbítero»), el enlace «Lecturas de la memoria» a sus lecturas, su propio texto de 75 palabras con la misma voz del texto del día, su dibujo con su nota de lo sembrado y el saludo «¡Feliz memoria de san…!». Las memorias opcionales saludan con «feliz memoria de», no con «feliz día de».
9. **La firma**: «© 2026 Osmancito», el símbolo ©, el año de publicación y el nombre del autor. Osmancito es el autor de las entradas.

## Los dibujos

Los dibujos se hacen con el procedimiento de ilustración del hotel, el **Pintor de Imágenes**, que convierte un texto en el pedido de pintura para una inteligencia artificial que genera imágenes. Quien publica elige de la lista del procedimiento el pintor que mejor se parezca al ambiente del texto. El encargo de cada dibujo pide la proporción cinco a ocho, escrita 5:8, es decir, vertical: ocho partes de alto por cinco de ancho. La proporción se escribe en el texto del pedido de pintura, sin fijarla por ninguna otra vía; al recibir el dibujo se comprueban sus dimensiones. El Pintor entrega los pedidos de pintura y los dibujos se generan con el motor de imágenes interno de la plataforma de la asistente. El dibujo se publica tal como lo entrega la inteligencia artificial, sin recortar ni redimensionar, comprimido como JPG con calidad del 75 %, que es el ajuste de compresión que hace liviano el archivo. En la página, cada dibujo enlaza a su propio archivo, para abrirlo a tamaño completo con un clic, y su ancho y su alto se escriben en la página, para que no salte al cargar.

## Los archivos

Cada entrada tiene su archivo **md**, que guarda el texto con marcas simples, en la carpeta `md`; su archivo **html**, la página que se abre en un navegador, en la carpeta `html`; y sus imágenes **jpg**, un formato de imagen, en la carpeta `img`. El md y el html son **gemelos**: dicen lo mismo y cambian siempre juntos.

Los nombres llevan la fecha de la entrada en seis cifras: dos para el año (las dos últimas), dos para el mes y dos para el día. El 23 de octubre de 2026 es `261023`. La entrada se llama `261023_leer-tiempo`: la fecha, un guion bajo y el título corto en minúsculas con guiones. Cada imagen se llama con la fecha, el título de la entrada y el título propio de la imagen, unidos con guiones bajos: `261023_leer-tiempo_la-nube-del-poniente.jpg`.

La página html lleva sus **etiquetas og**, que son los datos de la cabecera que dicen cómo se ve la tarjeta cuando alguien comparte el enlace: su título, su descripción y su imagen. La imagen de la tarjeta es la primera imagen de la entrada. La apariencia la da la **hoja de estilos** común del sitio, el archivo `base.css`, que define colores, letras y espacios de todas las páginas; ninguna página lleva estilos propios que la contradigan.

## El mensaje de la mañana

El **mensaje de la mañana** es el texto que se deja cada día en WhatsApp, el servicio de mensajes del teléfono, listo para que Osmancito lo copie y lo mande a su familia. Se deja hacia las 06:00 UTC-4, después de que la entrada esté publicada. Es un solo mensaje. Osmancito añade en él las **líneas centrales**, que son fragmentos breves que él escoge de la lectura del día y coloca entre los saludos.

El mensaje lleva sus partes en este orden, y cada parte va separada de la siguiente por un renglón en blanco:

1. **El enlace de la entrada**, primero y dentro del texto del mensaje. Va primero para que WhatsApp dibuje la **tarjeta**, que es el recuadro con el título, la descripción y la imagen de la página que el servicio arma con un enlace, y no repita la dirección escrita en el mensaje.
2. **El sol**: ☀️.
3. **El saludo de apertura**: «¡Buenos días!».
4. **El saludo del día**: «¡Feliz sábado 12 de diciembre!», con el día de la semana, el día del mes y el mes.
5. **El saludo de la fiesta o de la memoria**, cuando el día tenga una: «¡Feliz día de …!» para la fiesta del día y «¡Feliz memoria de san …!» para la memoria opcional. Es la misma regla de saludo que fija «La entrada».
6. **El cierre**: 🙋‍♂️.

Cuando el día no tenga fiesta ni memoria, el mensaje lleva sus demás partes en el mismo orden.

Los saludos del mensaje van en **cursiva**, que en WhatsApp se escribe con un guion bajo antes y otro después del texto, y no en negrita.

El mensaje del 12 de diciembre de 2026 queda así:

```
https://osmancitov.github.io/capilla/html/261212_vengo-a-vivir-en-medio-de-ti.html

☀️

_¡Buenos días!_

_¡Feliz sábado 12 de diciembre!_

_¡Feliz día de Nuestra Señora de Guadalupe!_

🙋‍♂️
```

## Revisión antes de entregar

Antes de publicar, se comprueba con la entrada a la vista:

1. **Fecha y fuente.** La lectura corresponde a la fecha de la entrada y se tomó de la página de la fuente de ese día.
2. **Antífona.** La cita está tomada de las lecturas del día, su fuente está verificada, su número sigue al del día anterior y su referencia no repite el nombre del libro.
3. **Texto del día.** Tiene 75 palabras, en presente de subjuntivo y primera persona del plural, sin encabezados ni jerga religiosa.
4. **Dibujos.** Cada dibujo se pidió en proporción 5:8 y al recibirlo se comprobaron sus dimensiones; lleva su nota de lo sembrado y se publica sin recortar ni redimensionar.
5. **Memorias.** Se cubrieron la fiesta del día, si la hay, y todas las memorias opcionales que el calendario de la fuente da, cada una con sus partes.
6. **Saludos y firma.** Los saludos usan «feliz día de» o «feliz memoria de» según corresponda, y la firma está al final.
7. **Estilo.** Elementos de Estilo se aplica con una excepción de género: la prosa lírica que este texto pide manda sobre cualquier consejo que la contradiga, y los demás consejos siguen valiendo.
8. **Archivos.** El md y el html dicen lo mismo, los nombres llevan la fecha en seis cifras, la página lleva sus etiquetas og y la hoja de estilos común, y la lista del README y la de `capilla.html` llevan la entrada arriba.
9. **Dominio Cero.** Cada palabra del texto tiene el significado del diccionario o una definición en su primera aparición.
10. **Página publicada.** Después de subir los cambios, la dirección de la entrada abre y muestra la entrada completa, con sus imágenes.
11. **Mensaje de la mañana.** El mensaje lleva el enlace de la entrada primero y dentro de su texto, un renglón en blanco entre cada parte, los saludos en cursiva y no en negrita, y el cierre, como fija «El mensaje de la mañana».

## Publicar

1. La entrada nueva se anota arriba del todo en la lista del README, y en la página de la sala, `capilla.html`, que lo refleja. Las listas van de lo más nuevo a lo más viejo.
2. Se publica directo, sin esperar confirmación.
3. Todo texto público cumple el dominio cero: cada palabra con el significado del diccionario o definida en su primera aparición.

© 2026 Osmancito
