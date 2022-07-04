>Este espacio está pensado para la descripción de intents realizados en DialogFlow para permitir la comunicación entre usuario final y bot.

## Generalidades.
Debido a que es necesario verificar la satisfacción y comodidad del usuario, ademas de hacer sentir al usuario que la comunicación es un poco más natural, fue necesario agregar la pregunta “¿Puedo ayudarte en algo más?” motivo por el cual esta se encuentra presente en cada respuesta a las preguntas frecuentes, de igual manera esta pregunta es la única que lleva una continuidad según la respuesta sea negativa o positiva.

<p align="center">
  <img width="690" height="120" src="https://user-images.githubusercontent.com/37200473/176990031-f8bd22b4-5d37-4ab2-9fee-bd91b06830ba.png">
</p>

# Preguntas frecuentes.
>Las preguntas frecuentes son una serie de preguntas proporcionadas por la biblioteca.

**1. ¿Quién me puede ayudar con el análisis de un documento en el gestor antiplagio Compilatio?**

Con sus respectivas respuestas.

<p align="center">
  <img width="690" height="370" src="https://user-images.githubusercontent.com/37200473/176996373-d6ded484-a5af-4b0c-9c4b-89ead277be0b.png">
</p>

**2. ¿Cómo puedo consultar las bases de datos fuera de la Universidad?**

Con sus respectivas respuestas.

<p align="center">
  <img width="690" height="370" src="https://user-images.githubusercontent.com/37200473/176996488-0f5940a7-9ee8-406b-b74f-6df120f9e2ab.png">
</p>

**3. ¿Es necesario crear una cuenta para descargar algún capítulo o páginas en Ebrary?**

Con sus respectivas respuestas.

<p align="center">
  <img width="690" height="370" src="https://user-images.githubusercontent.com/37200473/176996548-e354a60e-de9f-4c6a-a213-549f6a7cf5a1.png">
</p>

**4. ¿Por qué no puedo consultar libros de E-libro?**

Con sus respectivas respuestas.

<p align="center">
  <img width="690" height="370" src="https://user-images.githubusercontent.com/37200473/176996666-96493ba8-4379-41d5-a03e-d95d6cc86373.png">
</p>

**5. ¿Por qué no puedo descargar algún capítulo o páginas de Ebrary?**

Con sus respectivas respuestas.

<p align="center">
  <img width="690" height="370" src="https://user-images.githubusercontent.com/37200473/176996740-cea3d0a9-330c-496e-b6d7-c4886bffb863.png">
</p>

**6. ¿Puedo descargar completo un libro electrónico de la Biblioteca en PDF?**

Con sus respectivas respuestas.

<p align="center">
  <img width="690" height="370" src="https://user-images.githubusercontent.com/37200473/176996772-306feff2-6f49-4423-a668-ad9714763aff.png">
</p>

**7. ¿Cómo puedo descargar una tesis digital de la Universidad?**

Con sus respectivas respuestas.

<p align="center">
  <img width="690" height="370" src="https://user-images.githubusercontent.com/37200473/176996803-768b5829-0ebd-4611-8c26-1147b428ca51.png">
</p>

**8. ¿Cuáles son los horarios de biblioteca?**

Con sus respectivas respuestas.

<p align="center">
  <img width="690" height="370" src="https://user-images.githubusercontent.com/37200473/176996849-d2800fcc-879d-447b-be7a-01a862c429c4.png">
</p>

**9. ¿Con carné de investigador privado, puedo prestar material bibliográfico?**

Con sus respectivas respuestas.

<p align="center">
  <img width="690" height="370" src="https://user-images.githubusercontent.com/37200473/176996877-701dc7bd-8c1c-4575-97a6-e93496c94a8b.png">
</p>

**10. ¿Cuáles recursos electrónicos puedes consultar fuera de la Universidad?**

Con sus respectivas respuestas.

<p align="center">
  <img width="690" height="370" src="https://user-images.githubusercontent.com/37200473/176996908-c6aacf54-3f75-4f72-9de0-92f3b5602ba4.png">
</p>

**11. ¿Cómo puedo renovar material bibliográfico en línea?**

Con sus respectivas respuestas.

<p align="center">
  <img width="690" height="370" src="https://user-images.githubusercontent.com/37200473/176996946-3536d39f-3a3a-4ea9-b4b1-7055eb9f5fd9.png">
</p>

**12. ¿Cómo puedo efectuar una reserva de sala?**

Con sus respectivas respuestas.

<p align="center">
  <img width="690" height="370" src="https://user-images.githubusercontent.com/37200473/176996981-db915a46-5f1f-475b-9d94-e2956cba3965.png">
</p>

**13. ¿Cómo puedo consultar mi solvencia de usuario de Biblioteca?**

Con sus respectivas respuestas.

<p align="center">
  <img width="690" height="370" src="https://user-images.githubusercontent.com/37200473/176997030-c4e13be0-2d72-4bfc-8e5c-4a9e27b80bc5.png">
</p>


# FollowUp Intents (yes/no).
Los FllowUp Intents agregados fueron los de “yes” y “no”, los cuales solo fue necesario agregar la respuesta que dará el chat Bot al recibir alguna entrada que haga match con las que DialogFlow presenta.

<p align="center">
  <img width="351" height="141" src="https://user-images.githubusercontent.com/37200473/176997100-c5ecc10d-17b1-422d-8ce2-9215331e6934.png">
</p>

Las entradas relacionadas a las frases de entrenamiento "yes" y "no" únicamente tendrán sentido para el Bot cuando se ingresen luego de la respuesta del Bot a las preguntas frecuentes.

## YES.
Esta acción es necesaria para continuar el sentido de la conversación, agregado con la finalidad de no tener una conversación tan plana con el Bot y servir como puente entre consultas.

<p align="center">
  <img width="690" height="370" src="https://user-images.githubusercontent.com/37200473/176997164-2c0124a7-a64d-4ba4-97e1-e29cb101d369.png">
</p>

<p align="center">
  <img width="690" height="360" src="https://user-images.githubusercontent.com/37200473/176997193-d848d123-591c-4202-92f9-b4ce2fe1a67c.png">
</p>

## NO.
Esta acción es necesaria para dar "fin" a una conversación, de esta forma incentivar al usuario a llenar un formulario con el que podrá recolectarse información sobre la experiencia con el servicio.

<p align="center">
  <img width="690" height="370" src="https://user-images.githubusercontent.com/37200473/176997250-cd398642-2d40-4a90-a259-042e58860cd9.png">
</p>

<p align="center">
  <img width="690" height="360" src="https://user-images.githubusercontent.com/37200473/176997273-244f9ade-0d58-4ff0-a7e3-92c55871beb2.png">
</p>


# Respuesta a ofensas.
>Para este caso se han catalogado en dos secciones, ofensas como malas palabras y ofensas menores, bajo el nombre de "Dumb"

## Malas palabras.
Se ha agregado un lista con algunas malas palabras, las mas comunes para tener la funcionalidad. Ya que el chat Bot esta pensado para formar parte de una institución, la respuesta propuesta para el Bot es la siguiente:

<p align="center">
  <img width="690" height="370" src="https://user-images.githubusercontent.com/37200473/176997445-f59c5a20-4cf9-453d-b927-b919170f4af0.png">
</p>

## Dumb.
Tomadas como ofensas menores, será respuestas cortas por parte del Bot a entradas como  "tonto", "estupido" o "bobo", con los que mostrará la siguiente respuesta.

<p align="center">
  <img width="690" height="370" src="https://user-images.githubusercontent.com/37200473/176997476-28c950eb-1886-4424-af0b-8ff4f90f9a1d.png">
</p>


# Respuestas predeterminadas
>Respuestas proporcionadas por DialogFlow para facilitar el uso de la herramienta. <br>

Para este caso se han utilizado dos respuestas muy básicas y han sido levemente modificadas y son las siguientes:

<p align="center">
  <img width="690" height="370" src="https://user-images.githubusercontent.com/37200473/176997551-f739d905-33ac-4503-bf4b-3d2d0ff330ff.png">
</p>
