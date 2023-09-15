**Nombre:** Sebastián Morales Castillo

**Grupo:** 6

<img src="https://github.com/cadaeic628/bitacoras-2023-me/assets/113476340/39fa4146-311e-4b80-a1eb-5099dc001d92" alt="pato" width="200"/>

---

### Actividades

En la semana del miércoles 6 de septiembre se realizó la presentación sobre el arriendo de robots industriales y como estos se masificaron durante la pandemia y generaron conflictos éticos respecto a la pérdida de empleos. Luego procedimos a trabajar en el procesamiento de imágenes del duckiebot para que identificara objetos de color amarillo.

### Desafíos

Fue un desafío entender la API para procesar la imagen de la cámara y analizar los blobs de color amarillo, ya que tuvimos problemas principalmente por usar el código RGB para identificar el color amarillo, pero los intervalos entre los cuales se encierra este color fueron complejos de definir. Por esto, cambiamos a transformar la codificación de color a HSV, con lo cual bastaba con controlar el Hue para encontrar los tonos de amarillos que buscábamos, lo cual era mucho más simple. Los resultados se adjuntan en la foto de abajo (los patitos se encierran en rectángulos de color rojo para contraste):

<img src="https://github.com/cadaeic628/bitacoras-2023-me/assets/113476340/e1f8d2e2-afe4-42e3-ba65-9f5950d2768e" alt="duckibot_blobs" width="600"/>

### Aprendizajes

Nos dimos cuenta luego de volver nuevamente el día siguiente para mejorar el procesado de imágenes que el duckiebot no reconocía correctamente patos desde cierta distancia. En particular, si el pato estaba muy cerca lo contaba como dos por separado ya que el pico es de color naranja. Intentamos reconocer ambos colores aumentando el rango para poder reconocer el pato completo pero eso hacía que se reconocieran muchos otros objetos del fondo de la imagen, en la particular la mesa que es de tonos anaranjados y el cable ethernet de color amarillo pálido que estábamos usando. Comprendimos las limitaciones del modelo de procesamiento de imágenes aprendido en dicha capacitación, ya que al solo reconocer colores, no puede diferenciar un pato de otro objeto color amarillo y, aún más, varios patos relativamente cercanos eran considerados como uno solo. Esperamos aprender y mejorar el procesamiento de cada imagen en futuras capacitaciones.