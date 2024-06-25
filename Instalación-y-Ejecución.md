# Requisitos
Antes de instalar y ejecutar el proyecto, asegúrate de cumplir con los siguientes requisitos:

- Python 3.x: [Descargar Python](https://www.python.org/downloads/)
- pip: Viene incluido con Python 3.x

# Dependencias
El proyecto requiere la librería Pygame para funcionar. Sigue estos pasos para instalarla:

```
Abrir una terminal (Command Prompt en Windows, Terminal en macOS y Linux).
```

Ejecutar el siguiente comando:

```
pip install pygame
```

Esto descargará e instalará Pygame y todas sus dependencias necesarias.

# Instalación y ejecución

- Descargar los archivos del proyecto desde el repositorio de GitHub. Coloca los archivos en una carpeta de tu elección.

- La estructura del proyecto debería verse similar a esta:

```
/ClonBuscaminas
│
├── /assets         # Archivos de imagen
├── main.py         # Archivo principal para ejecutar el juego
├── settings.py     # Configuración del juego
├── sprites.py      # Definición de las clases y lógica del juego 
├── perder.wav      # Archivo de sonido en formato .wav 
├── ganar.wav      # Archivo de sonido en formato .wav 
├── wow.wav      # Archivo de sonido en formato .wav
└── README.md       # Información del proyecto
```
- Navegar a la carpeta del proyecto usando la terminal/símbolo del sistema/CMD.

```
cd ruta-a-la-carpeta-del-proyecto
```
- Ejecutar el juego con Python:

```
python main.py
```

Si todo está configurado correctamente, deberías ver la ventana del juego Buscaminas aparecer. Se pueden cambiar con ciertas limitaciones que se indica en `Estructura del código y lógica interna`.
<br><br>
Por defecto, el archivo "settings.py" se establece así:
```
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
```

Si desea ver el archivo completo, descargue el código o acceda a `Estructura del código y lógica interna`.


# Solución de Problemas Comunes
## Pygame no se instala correctamente
Verifica la versión de Python:

Asegúrate de estar utilizando Python 3.x. Puedes verificar tu versión de Python con el siguiente comando:

```
python --version
Actualizar pip:
```

Si estás utilizando una versión antigua de pip, actualízala con:

```
python -m pip install --upgrade pip
Reinstalar Pygame:
```

Si la instalación inicial falló, intenta reinstalar Pygame:

```
pip uninstall pygame
pip install pygame
```

## El juego no se ejecuta correctamente
### Verifica las rutas de los archivos:

Asegúrate de que todas las imágenes en la carpeta /assets están en el lugar correcto y que las rutas en settings.py son correctas.

### Errores en el código o configuración errónea:

Revisa los mensajes de error en la terminal. Estos pueden proporcionar pistas sobre qué parte del código está fallando.