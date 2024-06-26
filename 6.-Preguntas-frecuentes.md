
## ¿Cómo puedo cambiar el tamaño del tablero?
Puedes modificar el tamaño del tablero ajustando las variables en el archivo `settings.py`, como `ROWS` y `COLS`.

## ¿Cómo puedo cambiar la dificultad del juego?
En base a la pregunta anterior, puedes ajustar la dificultad modificando los valores en `settings.py`, como el número de filas, columnas y minas. Sin embargo, el número de minas no puede superar al producto de filas y columnas (número de casillas en pantalla). Asimismo, se deben tomar valores enteros positivos.

## ¿Qué debo hacer si el juego se cierra inesperadamente?
Asegúrate de tener instaladas todas las dependencias y de seguir correctamente los pasos de [Instalación y Ejecución](https://github.com/TomJordan1/ClonBuscaminas/wiki/Instalaci%C3%B3n-y-Ejecuci%C3%B3n).

## ¿Hay alguna manera de personalizar las imágenes utilizadas en el juego?
Sí, puedes reemplazar las imágenes en el directorio `assets/` con tus propias imágenes personalizadas para las casillas.

## ¿Es normal que con un número pequeño de minas y casillas se gane al presionar cualquiera?
Lamentablemente sí, es un bug que no se pudo corregir. Aunque como solución provisional se recomienda utilizar tableros de 10x10 o más y mínimo 10 minas para evitar posibles inconvenientes.
