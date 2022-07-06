>Manual de respuestas que genera el Bot, mediante Intents realizados en DialogFlow Messenger, el cual permite la comunicación entre el usuario final y el bot. 

## Generalidades.
Debido a que es necesario verificar la satisfacción y comodidad del usuario, además de hacer sentir al usuario que la comunicación es un poco más natural, fue necesario agregar la pregunta “¿Quieres seguir consultando eventos?”, motivo por el cual esta se encuentra presente en cada respuesta a las preguntas frecuentes que se le hace con respecto a los eventos que tiene la biblioteca, de igual manera esta pregunta es la única que lleva una continuidad según la respuesta sea negativa o positiva.

<p align="center">
  <img width="300" height="520" src="https://user-images.githubusercontent.com/37200473/177461693-4f35e5c2-cee8-4f57-a618-918d052a0e17.png">
</p>


# Nuevo diseño del Chat Bot.
Como parte del inicio del chat Bot podemos ver que la interfaz y mensaje de bienvenida aparece automáticamente alguien ingresa a la página web de la biblioteca UCA.

<p align="center">
  <img width="362" height="72" src="https://user-images.githubusercontent.com/37200473/177463643-d1293d4b-0db9-485d-89a5-58360f736f89.png">
</p>

Como segunda parte, podemos apreciar que la interfaz del chat Bot ha cambiado y que este ahora acepta otros mensajes, los cuales son respondidos de manera automatizada y dinámica como se muestra a continuación:

<p align="center">
  <img width="303" height="528" src="https://user-images.githubusercontent.com/37200473/177463241-b112b342-89c0-40d7-a0b1-6b5803b09a37.png">
</p>

Lo siguiente, son las respuestas que han sido configuradas en Dialogflow Messenger ante mensajes de bienvenida o saludo:

<p align="center">
  <img width="834" height="375" src="https://user-images.githubusercontent.com/37200473/177464108-dba65701-696c-4263-b76b-2b3025968e66.png">
</p>

<p align="center">
  <img width="834" height="160" src="https://user-images.githubusercontent.com/37200473/177464252-9afc4db1-1833-4aa8-a49a-46aa576099e7.png">
</p>

# Nuevos formatos de respuestas del Bot.
Esto como parte de mantener una conversación plena con el usuario y que pueda sentir como si estuviera siendo atendido por personal de la biblioteca.<br>

Como parte de la mejora principal que se planteó para desarrollar el proyecto era que este sirviera como medio informativo ante eventos que la biblioteca proporcione los cuales para la mayoría de los estudiantes son desconocidos. Es por ello que se añadieron preguntas y respuestas de índole informativa y que también este tuviera una dinámica diferente para llamar la atención del usuario. 

Las nuevas respuestas del Bot, son las siguientes:

## Respuesta por botón.
>Detalle de eventos proporcionados por la Biblioteca UCA.

<p align="center">
  <img width="300" height="520" src="https://user-images.githubusercontent.com/37200473/177465472-77e583d3-02d7-47ba-9bce-e570d9e7bc89.png">
</p>

Por medio de Dialogflow se realizaron las configuraciones ante preguntas frecuentes que puede realizar el usuario para conocer los eventos que realice la biblioteca.

<p align="center">
  <img width="570" height="190" src="https://user-images.githubusercontent.com/37200473/177465655-2942347b-d44f-415f-91bc-7788f28825d4.png">
</p>

Como parte de las nuevas preguntas/respuestas se añadieron nuevas opciones sobre los eventos principales que proporciona la Biblioteca, donde cada una redirige hacia los enlaces informativos compartidos por la biblioteca como se detallan a continuación:

<p align="center">
  <img width="561" height="300" src="https://user-images.githubusercontent.com/37200473/177465890-8091171d-2c55-4ac8-a8ed-7118152f40fe.png">
  <img width="561" height="300" src="https://user-images.githubusercontent.com/37200473/177465906-14939204-ea4c-48cb-9a24-6a4272b95b02.png">
  <img width="561" height="300" src="https://user-images.githubusercontent.com/37200473/177465919-adbd3aaa-c93c-48a5-88d7-a6a751fd04c6.png">
</p>


## Respuesta tipo información.
>Consulta de eventos específicos.

Como ejemplo, se configuró por medio de Dialogflow para dar información sobre el evento de Tertulias donde este responde a 3 tipos de preguntas y este lo muestra de manera ordenada conforme a la información que esté compartida por parte de la biblioteca.

* **Tertulias:**
<p align="center">
  <img width="300" height="520" src="https://user-images.githubusercontent.com/37200473/177466878-7d739b7e-492f-4b90-aaca-a11116ce40b5.png">
</p>

<p align="center">
  <img width="570" height="170" src="https://user-images.githubusercontent.com/37200473/177466988-2f5e0cdb-92b2-419b-b42f-daec605ff762.png">
</p>

* **Agenda Cultural:**
<p align="center">
  <img width="300" height="520" src="https://user-images.githubusercontent.com/37200473/177467219-1ab68091-0960-48f4-a1db-8cfa34129305.png">
</p>

Consulta de eventos durante los meses del año:
<p align="center">
  <img width="560" height="190" src="https://user-images.githubusercontent.com/37200473/177467311-89ad8c6b-b0d3-4943-901f-df024c7b9458.png">
</p>


## Respuesta por imagen.
Para este ejemplo se logró consolidar la información compartida para el mes de enero y dialogflow está configurado para proporcionar eventos de 3 meses del año tales como enero, abril y junio.

<p align="center">
  <img width="545" height="149" src="https://user-images.githubusercontent.com/37200473/177467801-b5ef5b6a-009b-440d-860d-03569c9fc256.png">
</p>

* **Para los eventos enero 2022:**
<p align="center">
  <img width="300" height="520" src="https://user-images.githubusercontent.com/37200473/177468102-b0f8f410-a4c8-4e87-b62d-a77ca60c25d6.png">
</p>

<p align="center">
  <img width="545" height="149" src="https://user-images.githubusercontent.com/37200473/177468243-540a2c6f-7f33-4a21-91a6-ea486fdf0e74.png">
</p>

## Despedida
Se configuró la opción de dejar de seguir consultando en el chat Bot implementando la opción de continuar y luego escribir la opción de ya no querer seguir consultando nada.

<p align="center">
  <img width="300" height="520" src="https://user-images.githubusercontent.com/37200473/177468488-380b84e2-a323-4c60-9382-3aa3d8c0952e.png">
</p>

**Posibles respuestas del usuario configuradas en DialogFlow, cuando este quiere seguir consultando los eventos de la biblioteca.**

<p align="center">
  <img width="570" height="190" src="https://user-images.githubusercontent.com/37200473/177468643-a8b53c7a-98c2-429f-a8c9-b99a0869e440.png">
</p>

**Posibles respuestas del usuario configuradas en DialogFlow, cuando este ya no quiere seguir consultando los eventos de la biblioteca.**
<p align="center">
  <img width="545" height="149" src="https://user-images.githubusercontent.com/37200473/177468657-f8c3f71e-9bec-47fd-bf41-103891f8a798.png">
</p>
