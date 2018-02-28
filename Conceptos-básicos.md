# Introducción a la detección de objetos

Cuando se habla de detección de objetos, realmente estamos hablando de técnicas de visión por computador mediante imágenes, videos (flujo de imágenes) o visión de estereotipo (donde también podemos obtener la distancia a la cámara, su tamaño, etc).

Para detectar los objetos partiremos de modelos (una imagen estándar del objeto) con los cuales queremos saber en qué parte de la imagen aparece este modelo, por ejemplo, supongamos que tengamos un modelo de persona, en este modelo surgen numerosos retos como.-

* Las personas pueden tener diferente tipo y color de ropa.
* Diferente postura.
* El día puede estar soleado y nublado, influyendo en la detección del objeto.

En pocas palabras debemos considerar las diferentes posibilidades para el objeto y para esto debemos modelarlos basándonos en la secuencia de procesamiento siguiente.-

Imagen

Dependiendo del objeto a modelar podemos primero extraer las características de este y después generar los modelos candidatos o viceversa, cuando tengamos los posibles candidatos debemos clasificarlos y en caso de existir redundancias debemos refinarlos para poder obtener los candidatos finales y por último realizar pruebas para ver si los modelos funcionan correctamente.

# Formación de imágenes

La secuencia de procesamiento anterior trabajara ingresando una imagen para el modelo inicial y como salida de este, la misma imagen pero ya con los elementos seleccionados que nos interesan como se muestra a continuación.-

Imagen

Hablando de las imágenes, estas son tomadas mediante un dispositivo, la imagen es considerada una matriz de puntos y a cada punto se le llama píxel, en una imagen a color, cada pixel está conformado por tres canales de color (RGB) y el rango de cada canal va de 0 (negro) a 255 (blanco).-

Imagen