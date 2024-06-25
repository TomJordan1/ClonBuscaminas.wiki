Esta separación clara entre main.py y sprites.py ayuda a organizar el proyecto de manera estructurada y facilita la comprensión y modificación del juego de Buscaminas. main.py se centra en la gestión del ciclo de vida del juego y la interacción con el usuario, mientras que sprites.py se encarga de la representación visual del tablero y la lógica de juego subyacente. Esto permite a los estudiantes explorar y aprender tanto la programación de juegos en Pygame como los principios de diseño de software modular y eficiente.

## Archivo main.py
Este archivo actúa como el punto de entrada y gestión principal del juego, coordinando la interfaz de usuario y la lógica del juego.

```
import pygame  # Importar el módulo pygame
from settings import *  # Importar todas las configuraciones del archivo settings
from sprites import *  # Importar todas las clases y funciones del archivo sprites

class Game:
    def __init__(self):
        pygame.init()
        self.screen = pygame.display.set_mode((WIDTH, HEIGHT))
        # Crear la pantalla del juego con las dimensiones especificadas
        
        pygame.display.set_caption(TITLE)
        # Establecer el título de la ventana del juego
        
        icon_path = os.path.join('assets', 'icon.png')
        icon = pygame.image.load(icon_path)
        pygame.display.set_icon(icon)
        # Cargar el icono desde la carpeta assets
        
        self.clock = pygame.time.Clock()
        # Crear un reloj para controlar la velocidad de actualización del juego
        
        self.font = pygame.font.Font(None, 36)
        # Fuente para el texto del botón
        
        self.wow_sound = pygame.mixer.Sound('wow.wav')
        # Cargar el sonido "wow"

    def new(self):
        self.board = Board()
        # Crear una nueva instancia del tablero
        
        self.board.display_board()
        # Mostrar el tablero en la pantalla

    def run(self):
        self.playing = True
        # Indicar que el juego está en marcha
        
        while self.playing:
            self.clock.tick(FPS)
            # Establecer la velocidad de fotogramas por segundo
        
            self.events()
            # Gestionar los eventos del juego
        
            self.draw()
            # Dibujar los elementos en la pantalla
        
        else:
            self.end_screen()
            # Mostrar la pantalla final si el juego ha terminado

    def draw(self):
        self.screen.fill(BGCOLOUR)
        # Rellenar la pantalla con el color de fondo
    
        self.board.draw(self.screen)
        # Dibujar el tablero en la pantalla
        
        pygame.display.flip()
        # Actualizar la pantalla

    def check_win(self):
        for row in self.board.board_list:
        # Recorrer cada fila del tablero
        
            for tile in row:
            # Recorrer cada casilla de la fila
        
                if tile.type != "X" and not tile.revealed:
                # Verificar si hay una casilla sin revelar que no sea una mina
        
                    return False
                # Si hay una casilla sin revelar, no hemos ganado
        
        return True
        # Si todas las casillas no minas están reveladas, hemos ganado

    def events(self):
        for event in pygame.event.get():
        # Gestionar los eventos de pygame
        
            if event.type == pygame.QUIT:
            # Si se cierra la ventana
        
                pygame.quit()
                # Cerrar pygame
                quit(0)
                # Salir del programa

            if event.type == pygame.MOUSEBUTTONDOWN:
            # Si se hace clic con el ratón
        
                mx, my = pygame.mouse.get_pos()
                # Obtener la posición del ratón
        
                mx //= TILESIZE
                # Convertir la posición en coordenadas de casilla
        
                my //= TILESIZE
                # Convertir la posición en coordenadas de casilla

                if event.button == 1:
                # Si se hace clic con el botón izquierdo
                
                    if not self.board.board_list[mx][my].flagged:
                    # Si la casilla no está marcada con una bandera
                    
                        if not self.board.dig(mx, my):
                        # Excavar la casilla y verificar si hay una mina
                        
                            pygame.mixer.music.load('perder.wav')
                            # Cargar el archivo de sonido de pérdida
                            
                            pygame.mixer.music.play()
                            # Reproducir el sonido de pérdida
                            
                            """ Si se ha hecho clic en una mina """
                            for row in self.board.board_list:
                            # Recorrer cada fila del tablero
                            
                                for tile in row:
                                # Recorrer cada casilla de la fila
                                
                                    if tile.flagged and tile.type != "X":
                                    # Si la casilla está marcada y no es una mina
                                    
                                        tile.flagged = False
                                        # Quitar la bandera
                                        
                                        tile.revealed = True
                                        # Revelar la casilla
                                        
                                        tile.image = tile_not_mine
                                        # Mostrar la imagen de casilla sin mina
                                        
                                    elif tile.type == "X":
                                    # Si la casilla es una mina
                                    
                                        tile.revealed = True
                                        # Revelar la mina
                                        
                            self.playing = False
                            # Terminar el juego
                            
                        else:
                            self.wow_sound.play()
                            # Reproducir el sonido "wow" si no es una mina

                if event.button == 3:
                # Si se hace clic con el botón derecho
                    
                    if not self.board.board_list[mx][my].revealed:
                        # Si la casilla no está revelada
                        
                        self.board.board_list[mx][my].flagged = not self.board.board_list[mx][my].flagged
                        # Marcar o desmarcar la casilla con una bandera

                if self.check_win():
                # Verificar si hemos ganado
                    
                    pygame.mixer.music.load('ganar.wav')
                    # Cargar el archivo de sonido de victoria
                    
                    pygame.mixer.music.play()
                    # Reproducir el sonido de victoria
                    
                    self.win = True
                    # Indicar que hemos ganado
                    
                    self.playing = False
                    # Terminar el juego
                    
                    for row in self.board.board_list:
                    # Recorrer cada fila del tablero
                    
                        for tile in row:
                        # Recorrer cada casilla de la fila
                        
                            if not tile.revealed:
                            # Si la casilla no está revelada
                            
                                tile.flagged = True
                                # Marcar la casilla con una bandera

    def end_screen(self):
        button_rect = pygame.Rect(WIDTH // 2 - 50, HEIGHT // 2 - 25, 100, 50)
        # Definir las dimensiones y posición del botón
        
        while pygame.mixer.music.get_busy():
            pygame.time.delay(100)
            # Esperar a que termine el sonido
        
        while True:
            for event in pygame.event.get():
            # Gestionar los eventos de pygame
                if event.type == pygame.QUIT:
                # Si se cierra la ventana
                    pygame.quit()
                    # Cerrar pygame
                    quit(0)
                    # Salir del programa

                if event.type == pygame.MOUSEBUTTONDOWN:
                # Si se hace clic con el ratón
                
                    if button_rect.collidepoint(event.pos):
                        # Si se hace clic en el botón
                        
                        return
                        # Volver al inicio del juego

            self.screen.fill(BGCOLOUR)
            # Rellenar la pantalla con el color de fondo
            
            pygame.draw.rect(self.screen, (0, 255, 0), button_rect)
            # Dibujar el botón en la pantalla
            
            text = self.font.render("Reiniciar :(", True, (255, 255, 255))
            # Crear el texto del botón
            
            text_rect = text.get_rect(center=button_rect.center)
            # Centrarse el texto en el botón
            
            self.screen.blit(text, text_rect)
            # Dibujar el texto en la pantalla
            
            pygame.display.flip()
            # Actualizar la pantalla

game = Game()
# Crear una instancia del juego

while True:
    game.new()
    # Iniciar un nuevo juego
    
    game.run()
    # Ejecutar el juego
```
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

```
import random # Importar el módulo random para la generación de números aleatorios

import pygame # Importar el módulo pygame para la creación del juego

from settings import * # Importar todas las configuraciones del archivo settings

# Lista de tipos
    # "." -> desconocido
    # "X" -> mina
    # "C" -> pista



### Representa una casilla en el tablero

class Tile:
    def __init__(self, x, y, image, type, revealed=False, flagged=False):
        self.x, self.y = x * TILESIZE, y * TILESIZE
        # Coordenadas de la casilla multiplicadas por el tamaño de la casilla
        
        self.image = image
        # Imagen de la casilla
        
        self.type = type
        # Tipo de la casilla (mina, pista, etc.)
        
        self.revealed = revealed
        # Indica si la casilla está revelada
        
        self.flagged = flagged
        # Indica si la casilla está marcada con una bandera

    def draw(self, board_surface):
        if not self.flagged and self.revealed:
        # Si la casilla no está marcada y está revelada
            
            board_surface.blit(self.image, (self.x, self.y))
            # Dibujar la imagen de la casilla en la superficie del tablero
            
        elif self.flagged and not self.revealed:
        # Si la casilla está marcada y no está revelada
        
            board_surface.blit(tile_flag, (self.x, self.y))
            # Dibujar la imagen de bandera en la casilla
            
        elif not self.revealed:
        # Si la casilla no está revelada
        
            board_surface.blit(tile_unknown, (self.x, self.y))
            # Dibujar la imagen de casilla desconocida

    def __repr__(self):
        return self.type
        # Representar la casilla por su tipo


### Representa el tablero de juego

class Board:
    def __init__(self):
        self.board_surface = pygame.Surface((WIDTH, HEIGHT))
        # Crear una superficie para el tablero
        
        self.board_list = [[Tile(col, row, tile_empty, ".") for row in range(ROWS)] for col in range(COLS)]
        # Crear una lista de listas que representa el tablero con casillas vacías
        
        self.place_mines()
        # Colocar las minas en el tablero
        
        self.place_clues()
        # Colocar las pistas en el tablero
        
        self.dug = []
        # Lista de casillas excavadas

    def place_mines(self):
        for _ in range(AMOUNT_MINES):
        # Colocar la cantidad de minas especificadas
        
            while True:
                x = random.randint(0, ROWS-1)
                # Generar una coordenada aleatoria para la fila
                
                y = random.randint(0, COLS-1)
                # Generar una coordenada aleatoria para la columna

                if self.board_list[x][y].type == ".":
                # Verificar si la casilla está vacía
                
                    self.board_list[x][y].image = tile_mine
                    # Asignar la imagen de la mina a la casilla
                    
                    self.board_list[x][y].type = "X"
                    # Cambiar el tipo de la casilla a mina
                    
                    break
                    # Salir del bucle una vez colocada la mina

    def place_clues(self):
        for x in range(ROWS):
        # Recorrer todas las filas
        
            for y in range(COLS):
            # Recorrer todas las columnas
            
                if self.board_list[x][y].type != "X":
                # Verificar si la casilla no es una mina
                
                    total_mines = self.check_neighbours(x, y)
                    # Contar las minas en las casillas vecinas
                    
                    if total_mines > 0:
                    # Si hay al menos una mina en las casillas vecinas
                    
                        self.board_list[x][y].image = tile_numbers[total_mines-1]
                        # Asignar la imagen correspondiente al número de minas vecinas
                        
                        self.board_list[x][y].type = "C"
                        # Cambiar el tipo de la casilla a pista

    @staticmethod
    def is_inside(x, y):
        return 0 <= x < ROWS and 0 <= y < COLS
        # Verificar si las coordenadas están dentro del tablero

    def check_neighbours(self, x, y):
        total_mines = 0
        # Inicializar el contador de minas vecinas
        
        for x_offset in range(-1, 2):
            # Recorrer las filas vecinas
            
            for y_offset in range(-1, 2):
                # Recorrer las columnas vecinas
                
                neighbour_x = x + x_offset
                # Calcular la coordenada de la fila vecina
                
                neighbour_y = y + y_offset
                # Calcular la coordenada de la columna vecina
                
                if self.is_inside(neighbour_x, neighbour_y) and self.board_list[neighbour_x][neighbour_y].type == "X":  # Verificar si la casilla vecina es una mina
                    total_mines += 1
                    # Incrementar el contador de minas vecinas

        return total_mines
        # Devolver el número total de minas vecinas

    def draw(self, screen):
        for row in self.board_list:
            # Recorrer todas las filas del tablero
            
            for tile in row:
                # Recorrer todas las casillas de la fila
                
                tile.draw(self.board_surface)
                # Dibujar cada casilla en la superficie del tablero
                
        screen.blit(self.board_surface, (0, 0))
        # Dibujar la superficie del tablero en la pantalla

    def dig(self, x, y):
        self.dug.append((x, y))
        # Añadir la casilla a la lista de excavadas
        
        if self.board_list[x][y].type == "X":
            # Si la casilla es una mina
            
            self.board_list[x][y].revealed = True
            # Revelar la casilla
            
            self.board_list[x][y].image = tile_exploded
            # Cambiar la imagen a mina explotada
            
            return False
            # Devolver False indicando que se ha hecho clic en una mina
            
        elif self.board_list[x][y].type == "C":
        # Si la casilla es una pista
        
            self.board_list[x][y].revealed = True
            # Revelar la casilla
            
            return True
            # Devolver True indicando que la excavación fue segura

        self.board_list[x][y].revealed = True
        # Revelar la casilla

        for row in range(max(0, x-1), min(ROWS-1, x+1) + 1):
        # Recorrer las filas vecinas
        
            for col in range(max(0, y-1), min(COLS-1, y+1) + 1):
            # Recorrer las columnas vecinas
            
                if (row, col) not in self.dug:
                # Si la casilla vecina no ha sido excavada
                
                    self.dig(row, col)
                    # Excavar la casilla vecina
                    
        return True
        # Devolver True indicando que la excavación fue segura

    def display_board(self):
        for row in self.board_list:
        # Recorrer todas las filas del tablero
            
            print(row)
            # Imprimir cada fila del tablero
```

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

Este archivo de configuración que contiene variables globales y ajustes personalizables para el juego.

```
import pygame # Importar el módulo pygame
import os # Importar el módulo para manipular rutas

###

###COLORES (r, g, b)

WHITE = (255, 255, 255)
# Definir color blanco

BLACK = (0, 0, 0)
# Definir color negro

DARKGREY = (40, 40, 40)
# Definir color gris oscuro

LIGHTGREY = (100, 100, 100)
# Definir color gris claro

GREEN = (0, 255, 0)
# Definir color verde

DARKGREEN = (0, 200, 0)
# Definir color verde oscuro

BLUE = (0, 0, 255)
# Definir color azul

RED = (255, 0, 0)
# Definir color rojo

YELLOW = (255, 255, 0)
# Definir color amarillo

BGCOLOUR = DARKGREY
# Definir color de fondo del juego

###

###CONFIGURACIÓN DEL JUEGO


TILESIZE = 32
# Tamaño de cada casilla

ROWS = 20
# Número de filas en el tablero

COLS = 20
# Número de columnas en el tablero

AMOUNT_MINES = 15
# Cantidad de minas en el tablero

WIDTH = TILESIZE * ROWS
# Ancho de la pantalla del juego

HEIGHT = TILESIZE * COLS
# Altura de la pantalla del juego

FPS = 60
# Velocidad de fotogramas por segundo

TITLE = "Buscaminas"
# Título de la ventana del juego

###

# Validación de configuraciones
try:
    if WIDTH <= 0:
        raise ValueError("WIDTH debe ser mayor que 0.")
        # Arroja error si el ancho es menor o igual a cero.
    if HEIGHT <= 0:
        raise ValueError("HEIGHT debe ser mayor que 0.")
        # Arroja error si la altura es menor o igual a cero.
    if TILESIZE <= 0:
        raise ValueError("TILESIZE debe ser mayor que 0.")
        # Arroja error si el tamaño de las casillas es menor o igual a cero.
    if FPS <= 0:
        raise ValueError("FPS debe ser mayor que 0.")
        # Arroja error si la cantidad fotogramos por segundo designada es menor o igual a cero.
    if ROWS <= 0:
        raise ValueError("ROWS debe ser mayor que 0.")
        # Arroja error si la cantidad de filas es menor o igual a cero.
    if COLS <= 0:
        raise ValueError("COLS debe ser mayor que 0.")
        # Arroja error si la cantidad de columnas es menor o igual a cero.
    if AMOUNT_MINES <= 0:
        raise ValueError("AMOUNT_MINES debe ser mayor que 0.")
        # Arroja error si la cantidad de minas es menor o igual que cero.
    if AMOUNT_MINES >= ROWS * COLS:
        raise ValueError("AMOUNT_MINES debe ser menor que el número total de casillas.")
        # Arroja error si la cantidad de minas iguala o supera la cantidad total de casillas.
except ValueError as ve:
    print(f"Error en las configuraciones: {ve}")
    # Imprime en la conolsa el error detectado.

###

tile_numbers = []
# Lista para las imágenes de los números de pistas

for i in range(1, 9):
# Recorrer los números del 1 al 8

tile_numbers.append(pygame.transform.scale(pygame.image.load(os.path.join("assets", f"Tile{i}.png")), (TILESIZE, TILESIZE)))
# Cargar y escalar las imágenes de los números de pistas

tile_empty = pygame.transform.scale(pygame.image.load(os.path.join("assets", "TileEmpty.png")), (TILESIZE, TILESIZE))
# Cargar y escalar la imagen de la casilla vacía

tile_exploded = pygame.transform.scale(pygame.image.load(os.path.join("assets", "TileExploded.png")), (TILESIZE, TILESIZE))
# Cargar y escalar la imagen de la mina explotada

tile_flag = pygame.transform.scale(pygame.image.load(os.path.join("assets", "TileFlag.png")), (TILESIZE, TILESIZE))
# Cargar y escalar la imagen de la bandera

tile_not_mine = pygame.transform.scale(pygame.image.load(os.path.join("assets", "TileNotMine.png")), (TILESIZE, TILESIZE))
# Cargar y escalar la imagen de la casilla sin mina

tile_unknown = pygame.transform.scale(pygame.image.load(os.path.join("assets", "TileUnknown.png")), (TILESIZE, TILESIZE))
# Cargar y escalar la imagen de la casilla sin abrir

tile_mine = pygame.transform.scale(pygame.image.load(os.path.join("assets", "TileMine.png")), (TILESIZE, TILESIZE))
# Cargar y escalar la imagen de la mina
```

- Funcionalidades Clave: Definición de constantes como tamaño del tablero (ROWS y COLS), número de minas (AMOUNT_MINES), colores (BGCOLOUR).

Como se mencionaba en `Instalación y Ejecución` el grado de variabilidad en este archivo no es total, ya que pueden surgir errores si no se tienen en cuenta las siguientes consideraciones:

- Al momento de personalizar la configuración del juego, hay que considerar números enteros positivos. 
- Se debe evitar que el número de minas sea mayor al número de casillas. 
- Si no se forman cuadrados con las filas y columnas, el programa puede bloquearse.

# Diagramas de flujo

main.py
![T4 5 - Ética y Filosofía Política (1) 1 of 1](https://github.com/TomJordan1/ClonBuscaminas/assets/166270855/4f29df09-cfa6-456f-a158-fd6b2822138c)
<br>
sprites.py
![Pérez López Tom Jordan - T9 (1) 1 of 1](https://github.com/TomJordan1/ClonBuscaminas/assets/166270855/4d7035e0-b1cb-4fb0-901c-309650b7cb66)

