>**Manual básico para el uso de DialogFlow Messenger, el cual pretende ser de ayuda y guía para usuarios que administrarán el chat Bot de la página web de la _Biblioteca P. Florentino Idoate, S.J._ de la Universidad Centroamericana José Simeón Cañas, El Salvador.**

# Introducción a Dialogflow Messenger.

La integración de Dialogflow Messenger proporciona un cuadro de diálogo de chat personalizable para tu agente que se puede insertar en un sitio web. El cuadro de chat se implementa como una ventana de diálogo que el usuario final puede abrir y cerrar. Cuando se abre, el cuadro de chat aparece sobre el contenido en la parte inferior derecha de la pantalla.

<p align="center">
  <img width="315" height="450" src="https://user-images.githubusercontent.com/37200473/177246636-12039718-d373-4ffd-9c98-925ad10c1bf6.png">
</p>

# Crear un proyecto

Para usar los servicios que proporciona Google Cloud, se debe de crear un debes crear un proyecto. En él, se organizan todos tus recursos de Google Cloud. Un proyecto consta de un conjunto de colaboradores, API habilitadas (y otros recursos), herramientas de supervisión, datos de facturación y controles de autenticación y acceso. Puedes crear uno o varios proyectos y usarlos para organizar tus recursos de Google Cloud en una jerarquía de recursos. Cuando creas un proyecto, toma nota del ID del proyecto. Necesitarás este ID para realizar llamadas a la API. Para obtener más información sobre los proyectos, consulta la documentación del Administrador de recursos.

La consola de Dialogflow ES (consulta la documentación, abre la consola) puede crear un proyecto básico de forma opcional cuando creas un agente. Si planeas usar tu proyecto para algo más que el acceso básico a una edición sin cargo o planeas usar la API, debes crear un proyecto con Google Cloud Console como se describe a continuación.

Te recomendamos crear proyectos separados para experimentos, pruebas y producción. Cada proyecto solo puede crear un agente de Dialogflow. Si necesitas varios agentes, deberás crear varios proyectos.

En la página del selector de proyectos de Google Cloud Console, selecciona o crea un proyecto de Google Cloud.

# Configuración y prueba.

Para configurar y habilitar Dialogflow Messenger, sigue estos pasos:
1. Ve a la [consola de Dialogflow ES](https://dialogflow.cloud.google.com/).
2. Haz clic en Integrations, en el menú de la barra lateral izquierda.
3. Haz clic en Dialogflow Messenger.
4. Se abrirá un cuadro de diálogo de configuración.
5. Selecciona un [entorno](https://cloud.google.com/dialogflow/docs/agents-versions).
6. Haz clic en Habilitar.
7. Copia el código de inserción para pegarlo en tu sitio web.
8. Haz clic en Probar ahora para probar tu agente.
9. En la esquina inferior derecha de la ventana, aparece un botón con el logotipo de Dialogflow. Haz clic en este botón.
10. Se abrirá un cuadro de diálogo de chat con el que podrás interactuar.
11. Cierra el cuadro de chat cuando hayas terminado la prueba.
12. Haz clic en Cerrar en el cuadro de diálogo de configuración.

# Insercion
Pega el código de inserción que copiaste antes en una página web de tu sitio web. Los elementos HTML `<script>` y <br> `<df-messenger>` deben estar en el elemento `<body>` de la página. Para generar diseños con capacidad de respuesta, agrega lo siguiente a tu página: `<meta name="viewport" content="width-device-width, initial-scale=1">`

## Interacciones de la API 
Si no usas una de las opciones de la integración, debes escribir el código que interactúa directamente con el usuario final. También debes interactuar directamente con la API de Dialogflow en cada turno de la conversación para enviar las expresiones del usuario final y recibir coincidencias de intent. En el siguiente diagrama, se muestra el flujo de procesamiento en el momento en el que se interactúa con la API.

<p align="center">
  <img width="920" height="381" src="https://user-images.githubusercontent.com/37200473/177248816-7e6dcb75-b52d-443c-9d02-6eadfc7fb685.png">
</p>

1. El usuario final escribe o dice una expresión.
2. Tu servicio envía esta expresión del usuario final a Dialogflow en un mensaje de solicitud de detección de intent.
3. Dialogflow le envía un mensaje de respuesta de intent de detección a tu servicio. Este mensaje contiene información sobre el intent coincidente, la acción, los parámetros y la respuesta definida para ese intent.
4. El servicio realiza acciones según sea necesario, como consultas a las bases de datos o llamadas externas a la API.
5. Tu servicio envía una respuesta al usuario final.
6. El usuario final ve o escucha la respuesta.

# Compilar un agente desde cero mediante el uso de las recomendaciones 
En este instructivo, se explica el proceso de compilación de un agente desde cero de acuerdo con las recomendaciones del diseño de conversaciones. Usamos la mayoría de las características y los componentes de Dialogflow con el fin de compilar un agente que pueda proporcionar los servicios que aparecen a continuación para una tienda de bicicletas:

* Contarle al usuario las horas de operación.
* Programar citas.

Las lecciones del instructivo incluyen lo siguiente:

* Cómo usar Dialogflow para compilar un agente de trabajo desde cero.
* Cómo comprender y aplicar las recomendaciones del diseño de conversaciones.
* Cómo integrar un agente en la API del Calendario de Google.

<p align="center">
  <img width="721" height="515" src="https://user-images.githubusercontent.com/37200473/177249733-1f862156-72b7-4ad4-9a25-d39bfb65cd5b.png">
</p>

# Mensajes de respuesta enriquecida. 
Muchas de las plataformas de integración admiten mensajes de respuesta enriquecida específicos de las plataformas. Estos mensajes se pueden usar para proporcionar al usuario final más que solo respuestas de texto. Existe una variedad de tipos de respuestas para elegir. Por ejemplo, puedes mostrar imágenes, reproducir audio o proporcionar botones. Cada plataforma admite un subconjunto de los tipos de respuesta disponibles.

## ¿Dónde encontrar estos datos?
Cuando compilas un agente, es más común usar la consola de Dialogflow ES (consulta la documentación, abre consola). En las instrucciones que se detallan a continuación, nos enfocaremos en el uso de la consola. Para acceder a los datos de respuesta del intent, sigue estos pasos:

1. Ve a la [consola de Dialogflow ES](https://dialogflow.cloud.google.com/)
2. Selecciona un agente.
3. En el menú de la barra lateral izquierda, selecciona Intents.
4. Selecciona un intent.
5. Desplázate hacia abajo hasta la sección Respuestas.

Si compilas un agente con la API en lugar de la consola, consulta la referencia de los intents. Los nombres de los campos de la API son similares a los de la consola. En las instrucciones que se detallan continuación, se resaltan las diferencias importantes entre la consola y la API.

# Agrega mensajes de respuesta enriquecida.
La sección Responses (Respuestas) tiene pestañas para cada plataforma, entre las que se incluye una default (predeterminada). Puedes definir respuestas para la plataforma predeterminada, que se pueden usar en todas las plataformas.

<p align="center">
  <img width="720" height="324" src="https://user-images.githubusercontent.com/37200473/177456640-ee6e4948-b914-41b9-8edf-15e5b9b59b5e.png">
</p>

Puedes definir respuestas para las pestañas específicas de las plataformas, que solo funcionan en las plataformas correspondientes. También puedes usar las respuestas predeterminadas de una plataforma específica, para que no tengas que crear respuestas de texto duplicadas en todas las plataformas.

<p align="center">
  <img width="455" height="487" src="https://user-images.githubusercontent.com/37200473/177457094-1c1ed7ca-1552-46bc-8233-07fb89a25960.png">
</p>

## Sigue estos pasos para agregar mensajes de respuesta enriquecida:

1. Selecciona la pestaña de la plataforma que deseas. Si no se muestra la pestaña de la plataforma deseada, haz clic en el botón agregar add y selecciónala.
2. Haz clic en el botón Add Responses (Agregar respuestas). Aparecerá un menú desplegable en el que se muestran los tipos de respuestas que admite la plataforma.
3. Elige el tipo de respuesta. Estos se describen a continuación.
4. Ingresa los campos para el tipo de respuesta seleccionado.
5. Agrega más respuestas y pestañas de plataforma, según sea necesario. Puedes agregar hasta 10 mensajes ordenados en cada pestaña.
6. Haz clic en Guardar.

Puedes usar las referencias de parámetros en las respuestas para hacer referencia a los parámetros proporcionados por el usuario final o los eventos del entorno de ejecución.

### Respuestas de texto
De forma predeterminada, las respuestas de texto le envían una respuesta en forma de texto al usuario final.

Si el texto a voz está habilitado para un agente o lo piden las solicitudes de intents de detección, el texto proporcionado se usa a fin de sintetizar la voz y reproducir el audio. En este caso, en el texto proporcionado, se puede usar el lenguaje de marcación de síntesis de voz (SSML) de forma opcional.

Los campos son los siguientes:<br>
* Lista de texto o entradas SSML.
* Cuando ingreses una respuesta, presiona Mayúsculas + Intro para ingresar una línea nueva o solo Intro para ingresar otra respuesta de texto.

Se aplica la siguiente limitación:
* Máximo de 300 entradas de texto por respuesta de texto.
* Respuestas de imagen.

Las respuestas de imagen envían una imagen al usuario final. Tienen los siguientes campos:

* URL de acceso público de la imagen





