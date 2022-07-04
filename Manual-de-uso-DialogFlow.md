>**Manual básico  para usuarios sobre el uso adecuado de DialogFlow para chat Bot de biblioteca.**

# Gestionar las preguntas y respuestas del Bot.
DialogFlow es capaz de almacenar información importante, además de herramientas que ayudaran a analizar el uso del mismo.
<br>

Una vez en la pantalla principal de DialogFlow, es necesario ubicarse en la sección de Intents:

![image](https://user-images.githubusercontent.com/37200473/176990452-cce8b81b-4076-4265-9080-e053478310fc.png)

<br>En la barra de la izquierda tenemos varias herramientas, de las cuales nos interesan dos en particular<br>
<p align="center">
  <img width="280" height="440" src="https://user-images.githubusercontent.com/37200473/176990511-d4babb83-359c-458e-9060-ed311b30291c.png">
</p>

## History.
Esta herramienta permite ver el historial de conversaciones del bot con los diferentes usuarios, almacenando la siguiente información.
* Duración de la conversación.
* Mensajes de la conversación.
* Mensajes que no han logrado ser contestados.

El ultimo punto es uno de los más importantes, ya que desde aquí puede saberse si ha habido algún problema por una pregunta que haya ingresado el usuario.
<p align="center">
  <img width="640" height="360" src="https://user-images.githubusercontent.com/37200473/176990933-7c5d4873-8fcd-459e-be4c-cad77b40fb0c.png">
</p>
En este caso vemos que hay una advertencia que nos indica que no hubo "match" entre preguntas y respuestas, es decir que no se pudo dar una respuesta y salto el intent Fallback.

## Analytics.
Aquí encontraremos dos pestañas, la que nos interesa es la de "Legacy", aquí encontraremos información importante sobre el uso del Bot, como:
* Sesiones.
* Queries por sesión.
* Intents realizados.
* Flujo de sesiones.

### Sesiones.
Aquí puede encontrarse información sobre las conexiones que se han hecho con el chatbot, además de las consultas realizadas por sesión como un promedio en forma de gráfica.
<p align="center">
  <img width="640" height="360" src="https://user-images.githubusercontent.com/37200473/176991139-e41eadcf-1875-435c-aa12-6723fe42fe83.png">
</p>

### Intents.
Se refiere al uso de los intents en el chat, nos brinda información de uso y nos permite ver si ese intent ha sido el ultimo en utilizarse en alguna conversación (exit).
<p align="center">
  <img width="700" height="470" src="https://user-images.githubusercontent.com/37200473/176991226-4edad11c-ea84-45e7-859d-7f64c2178cc3.png">
</p>

### Flujo de sesión.
Nos presenta de manera gráfica el uso de los intents en las conversaciones.
<p align="center">
  <img width="700" height="470" src="https://user-images.githubusercontent.com/37200473/176991320-92cc1758-d9c1-44d3-b347-92acc4067ffe.png">
</p>

# ¿Cómo identificar si hace falta agregar una pregunta?
Con la finalidad de conocer la satisfacción de los usuario, se ha agregado al chat Bot un botón para completar un formulario el cual servirá de retroalimentación, de esta manera puede conocerse tanto la experiencia como los fallos encontrados por los usuarios.<br>

<p align="center">
  <img width="640" height="280" src="https://user-images.githubusercontent.com/37200473/176992707-438c3e1b-e07f-44c0-8e27-cf6b2e4785a9.png">
</p>

<p align="center">
  <img width="640" height="150" src="https://user-images.githubusercontent.com/37200473/176992756-fa4e926c-9694-488a-9635-05e26cb4c3ca.png">
</p>

Ayudados con la sección de respuestas del formulario de Google es posible obtener la pregunta y así agregarla al Bot.

# Agregar preguntas.
Una vez identificada la pregunta que debe agregarse es necesario agregarla a DialogFlow, de lo contrario, si más usuarios tienen la misma duda la respuesta siempre será la siguiente:
<p align="center">
  <img width="320" height="206" src="https://user-images.githubusercontent.com/37200473/176992896-c3d549de-bb15-49a6-bb66-4f3af79f9936.png">
</p>

Una vez en la pantalla principal de DialogFlow, es necesario ubicarse en la sección de Intents:<br>
![image](https://user-images.githubusercontent.com/37200473/176996117-3a9ed131-d461-4240-860e-64d7c132e4a7.png)

Seleccionar la opción "CREATE INTENT", lo cual nos llevara a la siguiente ventana en la que crearemos nuestro instent, colocaremos un nombre para identificarlo, en este caso "Reglamento".

![image](https://user-images.githubusercontent.com/37200473/176996119-7e7ab7f0-f30d-481b-b90a-89e25c26799d.png)

## Agregar frases de entrenamiento. Preguntas que harán los usuarios.
<p align="center">
  <img width="640" height="230" src="https://user-images.githubusercontent.com/37200473/176993356-f5400ac5-5b50-4431-b5b9-4f160d09d7c9.png">
</p>

Es posible agregar aun más frases de entrenamiento que ayudarán al Bot a identificar de mejor manera la respuesta del Bot frente a distintas formas de escribir la pregunta (Por parte de los usuarios).
<p align="center">
  <img width="640" height="230" src="https://user-images.githubusercontent.com/37200473/176993437-87ab7205-fb56-4a78-b6fd-493460983248.png">
</p>

## Agregar respuestas del Bot. (Deben ser dos)
Estas serán las respuestas del Bot frente a la pregunta que se le haga. La segunda respuesta debe ser la pregunta "¿Puedo ayudarte con algo más?" para que de esta manera la conversación no se mantenga estática.
<p align="center">
  <img width="640" height="330" src="https://user-images.githubusercontent.com/37200473/176994451-9f882b99-0313-4b6c-b865-bcd20b39d8c7.png">
</p>

## Guardar los cambios.
En la parte superior, se encuentra un botón para guardar los cambios realizados, de esta manera el Bot aprenderá lo que se acaba de agregar al intent.
<p align="center">
  <img width="234" height="59" src="https://user-images.githubusercontent.com/37200473/176994542-cd865b75-c809-44cd-8334-e05e4c02f350.png">
</p>

## Realizar una prueba.
Ahora al realizar la pregunta al Bot nuevamente, si tendrá una respuesta.
<p align="center">
  <img width="334" height="330" src="https://user-images.githubusercontent.com/37200473/176994574-95f85084-cf39-418b-9d90-ed4cb5eb620b.png">
</p>

# Agregar FollowUp.
Los FollowUps son necesarios para darle seguimiento a una conversación y no solamente mantenerlo como pregunta-respuesta, para este caso será necesario agregar los FollowUps "yes" y "no".

## Agregar FollowUps.
Para agregarlo hay que buscar el intent agregado con anterioridad, y seleccionar la siguiente opción: 
<p align="center">
  <img width="640" height="210" src="https://user-images.githubusercontent.com/37200473/176994723-ece7f49f-65fd-49de-b51c-84a1ce1234e4.png">
</p>

**Seleccionar "yes" y luego seleccionar "no".**
<p align="center">
  <img width="640" height="280" src="https://user-images.githubusercontent.com/37200473/176994925-639db668-b699-407d-abde-48876af59f79.png">
</p>

Ahora el intent se mostrara de la siguiente manera:
<p align="center">
  <img width="640" height="80" src="https://user-images.githubusercontent.com/37200473/176994992-a552f850-c3d5-41d7-b9b9-f162c294b752.png">
</p>

Al acceder al FollowUps creado, notaremos que ya tiene una lista de frases, por lo que únicamente es necesario agregar las respuestas.
<p align="center">
  <img width="660" height="410" src="https://user-images.githubusercontent.com/37200473/176995049-d296f9c7-4975-4b8f-aedf-f802bc34a12f.png">
</p>

**Al ser un FollowUp - no deberemos agregar las siguientes respuestas:**
<p align="center">
  <img width="660" height="380" src="https://user-images.githubusercontent.com/37200473/176995138-13bf684b-8afa-4996-8e9f-39db5928922a.png">
</p>

Primera respuesta:
> Gracias por usar el chat Bot de la biblioteca.

Segunda respuesta:
>Para mejorar la experiencia de usuario te pedimos que si tienes tiempo, llenes el formulario que encontraras al hacer clic sobre el icono de signo de exclamación.

**Si se trata de un FollowUps - yes**
<p align="center">
  <img width="660" height="370" src="https://user-images.githubusercontent.com/37200473/176995308-ecb3c144-bd81-4f2b-8e02-8c380ff32ccb.png">
</p>

Primera respuesta:
>¡Bien!

Segunda respuesta:
>¿Con que puedo ayudarte?

## Guardar los cambios.
En la parte superior se encuentra un botón para guardar los cambios realizados, de esta manera el Bot aprenderá lo que se acaba de agregar al intent.

<p align="center">
  <img width="234" height="59" src="https://user-images.githubusercontent.com/37200473/176994542-cd865b75-c809-44cd-8334-e05e4c02f350.png">
</p>

# Modificar respuestas.
Una vez en la pantalla principal de DialogFlow, es necesario ubicarse en la sección de Intents:

![image](https://user-images.githubusercontent.com/37200473/176995467-1d7208f8-a55e-431d-94e5-ad5220f13e8a.png)

De la lista de intents seleccionar la que se desee modificar. Luego de seleccionarla navegar hasta la sección 
**"Response"**.

<p align="center">
  <img width="650" height="370" src="https://user-images.githubusercontent.com/37200473/176995521-73ea252d-f1fd-440b-aa61-5e4a717e9c25.png">
</p>

Ahora realizar las modificaciones necesarias para tener la respuesta deseada.
<p align="center">
  <img width="650" height="370" src="https://user-images.githubusercontent.com/37200473/176995638-e6446738-076b-48b2-b7ba-3d0bef781963.png">
</p>

## Guardar los cambios.
En la parte superior se encuentra un botón para guardar los cambios realizados, de esta manera el Bot aprenderá lo que se acaba de agregar al intent.
<p align="center">
  <img width="234" height="59" src="https://user-images.githubusercontent.com/37200473/176994542-cd865b75-c809-44cd-8334-e05e4c02f350.png">
</p>
