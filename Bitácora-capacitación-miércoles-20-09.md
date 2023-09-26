**Nombre:** Sebastián Morales Castillo

**Grupo:** 6

<img src="https://github.com/cadaeic628/bitacoras-2023-me/assets/113476340/39fa4146-311e-4b80-a1eb-5099dc001d92" alt="pato" width="200"/>

---

### Actividades

En la semana del miércoles 20 de septiembre se realizó la presentación sobre la inteligencia artificial para coordinar robots y apagar un incendio y sus implicancias éticas del mal uso que se le puede dar a esta tecnología, para la guerra por ejemplo. Luego procedimos a trabajar en el procesamiento de imágenes del duckiebot para que identificara la distancia a la que se encuentra cada objeto, para posteriormente reconocer objetos de otros colores y finalmente calibrar la cámara del robot.

### Desafíos

Fue un desafío encontrar el valor perfecto de la distancia focal para que el duckiebot detectara las distancias correctamente. Por lo que primero tratamos de que reconociera distancias y luego calibramos la cámara para tener una distancia focal más fidedigna. Como nos sobró tiempo luego de calibrar la cámara decidimos trabajar en el freno de emergencia enviando la distancia del pato más cercano por un tópico de ROS desde ```cv_template.py``` hasta el archivo que controla el input del joystick, para que cuando detectara un pato por debajo de una distancia umbral (20 cm) frenara automáticamente. Luego nos dimos cuenta que hay que dejar libre los demás movimientos, esto es, el retroceso y doblar, ya que sino el duckiebot no puede moverse más luego de ver un pato. Por último retocamos los movimientos del robot, ya que este no se movía correctamente y a veces le faltaba fuerza para girar en materiales con demasiada fricción como las calles de goma de duckietown.

### Aprendizajes

El procesamiento de imágenes por color no es suficiente para detectar correctamente los patos, ya que cae en el error de detectar incorrectamente otros elementos amarillos de la escena, como también en el error de tomar patos como uno solo si estos están demasiado cerca.