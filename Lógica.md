# Estructura del código y lógica interna

Esta separación clara entre main.py y sprites.py ayuda a organizar el proyecto de manera estructurada y facilita la comprensión y modificación del juego de Buscaminas. main.py se centra en la gestión del ciclo de vida del juego y la interacción con el usuario, mientras que sprites.py se encarga de la representación visual del tablero y la lógica de juego subyacente. Esto permite a los estudiantes explorar y aprender tanto la programación de juegos en Pygame como los principios de diseño de software modular y eficiente.

## Archivo main.py
Este archivo actúa como el punto de entrada y gestión principal del juego, coordinando la interfaz de usuario y la lógica del juego.

### Funciones y métodos:
#### Inicialización del juego:

- Importa los módulos necesarios como pygame y configuraciones desde settings.
- Inicia Pygame y configura la ventana del juego (WIDTH, HEIGHT).
- Carga el icono y establece el título de la ventana del juego.
- Configura el reloj para controlar la velocidad de fotogramas.
- Carga sonidos y configuraciones adicionales necesarias para el juego.

#### Bucle Principal del Juego (run):

- Controla el flujo principal del juego mientras self.playing sea verdadero.
- Maneja la velocidad de fotogramas con clock.tick(FPS).
- Gestiona eventos del usuario como clics de ratón y cierre de ventana.
- Dibuja elementos en la pantalla utilizando métodos definidos en sprites.py.

#### Funciones Auxiliares:

- check_win: Verifica si se ha ganado el juego.
- end_screen: Muestra la pantalla final del juego al finalizar.

## Archivo sprites.py
Este archivo contiene las clases y funciones necesarias para representar y gestionar los elementos gráficos y lógicos del juego.

### Clases:

#### Clase Tile:
Representa cada casilla individual en el tablero.

- Atributos: x, y (posición), image (imagen de la casilla), type (tipo de casilla), revealed (estado de revelación), flagged (estado de marcado con bandera).
- Métodos: __init__, draw, __repr__.

#### Clase Board:
Representa el tablero de juego.
- Atributos: board_surface (superficie del tablero), board_list (lista de casillas), dug (lista de casillas excavadas).
- Métodos: __init__, place_mines, place_clues, check_neighbours, draw, dig, display_board.
#### Funciones Auxiliares:

Métodos estáticos dentro de Board como is_inside (verifica si una posición está dentro del tablero) y check_neighbours (cuenta minas adyacentes).

## settings.py

- Descripción: Archivo de configuración que contiene variables globales y ajustes personalizables para el juego.
- Funcionalidades Clave: Definición de constantes como tamaño del tablero (ROWS y COLS), número de minas (AMOUNT_MINES), y colores (BGCOLOUR).

# Diagramas de flujo