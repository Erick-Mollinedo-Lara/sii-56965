#Erick Mollinedo Lara A408 56965
# Prácticas de Sistemas: Juego de Tenis 2D (C++, OpenGL & IPC)

Repositorio correspondiente a las prácticas de la asignatura, donde se desarrolla un juego interactivo de tenis/pong bidimensional en C++ (OpenGL/FreeGLUT) y se amplía con una arquitectura de Comunicación Entre Procesos (IPC) mediante tuberías FIFO en Linux.

---

## Estructura de las Prácticas

---

##  PRÁCTICA 1: Dinámica, Física y Movimiento del Juego

###  Objetivo
Desarrollar la lógica fundamental del juego en C++ y OpenGL: renderizado gráfico, control por teclado de las raquetas, cinemática de la pelota, detección de colisiones y conteo de tantos.

###  Tareas y Cambios Realizados

1. **Movimiento y control de las raquetas (`Raqueta.cpp` / `Raqueta.h`):**
   * Definición de las coordenadas de las paletas (`x1, y1` a `x2, y2`) para ambos jugadores.
   * Implementación y calibración del método `Mueve(float t)` para lograr un desplazamiento vertical suave, reactivo y proporcionado a la velocidad del juego.
   * Vinculación con los eventos de teclado para mover cada raqueta de manera independiente.

2. **Cinemática y velocidad de la pelota (`Esfera.cpp` / `Esfera.h`):**
   * Configuración en el constructor `Esfera::Esfera()` de sus propiedades físicas: radio (`radio = 0.6f`) y vector de velocidad inicial (`velocidad.x = 3`, `velocidad.y = 3`).
   * Actualización continua de su posición en `Mueve(float t)` en función del delta de tiempo (`t`).

3. **Colisiones, marcador y corrección del saque (`Mundo.cpp`):**
   * Detección de rebotes contra paredes superior/inferior y contra las raquetas.
   * Detección de punto cuando la bola supera los límites laterales.
   * **Corrección del reinicio (saque):** Se corrigió la desaceleración que sufría la pelota tras marcar un tanto, asegurando que la velocidad reasignada en el saque sea consistente con la velocidad rápida inicial.

---

## PRÁCTICA 2: Comunicación Entre Procesos (IPC) con FIFO

###  Objetivo
Desacoplar la interfaz visual del registro de eventos mediante técnicas de concurrencia y **Comunicación Entre Procesos (IPC)** usando una tubería con nombre (**FIFO / Named Pipe**) en Linux.

###  Tareas y Cambios Realizados

1. **Creación del canal de comunicación (FIFO):**
   * Creación de un archivo especial de tubería con nombre en el sistema de archivos (`mkfifo`) para conectar dos procesos independientes sin compartir memoria directa.

2. **Adaptación del juego `tenis` como Productor (`Mundo.cpp`):**
   * Modificación del juego para que, al producirse un tanto, escriba el evento formateado en la tubería FIFO en lugar de bloquear el hilo de renderizado gráfico con salidas por pantalla.

3. **Desarrollo del proceso `logger` como Consumidor (`logger.cpp`):**
   * Creación de un programa en consola independiente que abre la FIFO en modo lectura.
   * Al iniciar, queda a la espera de datos:
     ```text
     logger iniciado. Esperando datos...
     ```
   * Cada vez que recibe un mensaje a través de la tubería, procesa e imprime el marcador actualizado en tiempo real:
     ```text
     Jugador 1 marca 1 punto, lleva un total de 1 puntos.
     Jugador 2 marca 1 punto, lleva un total de 1 puntos.
     ```

4. **Ventajas de la solución:**
   * **Desacoplamiento:** El juego gráfico no pierde rendimiento por operaciones de entrada/salida (I/O).
   * **Modularidad:** El logger puede ejecutarse, reiniciarse o redirigirse a un archivo de registro en disco sin alterar el código del juego.

---

## PRÁCTICA 3: Comunicación por Archivo Proyectado en Memoria (mmap) y Bot

### Objetivo
Implementar un mecanismo de Comunicación Entre Procesos (IPC) mediante proyección de archivos en memoria (`mmap`) en Linux para desarrollar un programa autónomo (`bot`) que controle la raqueta 1 de forma automática.

### Tareas y Cambios Realizados

1. **Definición de la estructura de memoria compartida (`DatosMemCompartida.h`):**
   * Creación de la estructura en `include/` con los objetos `esfera`, `raqueta1` y la variable entera `accion` (1: arriba, -1: abajo, 0: quieto).
   * Incorporación de directivas `#pragma once` en las cabeceras (`Raqueta.h` y `Esfera.h`) para evitar errores de redefinición de clases al incluirse en múltiples módulos.

2. **Adaptación del juego `tenis` como Servidor de Memoria (`Mundo.cpp` / `Mundo.h`):**
   * Declaración del atributo puntero a `DatosMemCompartida` en `Mundo.h` e inicialización segura a `NULL` en el constructor para evitar fallos de segmentación.
   * En `Init()`: creación del archivo `/tmp/memoria_tenis` con `open()`, dimensionamiento exacto con `ftruncate()`, proyección en memoria virtual con `mmap()` y cierre del descriptor con `close()`.
   * En `OnTimer()`: volcado en cada ciclo de las posiciones de la esfera y el jugador 1 en la memoria compartida, y lectura de la acción enviada por el bot para invocar `OnKeyboardDown` (`'w'` o `'s'`).

3. **Desarrollo del proceso autónomo `bot` (`bot.cpp`):**
   * Apertura y mapeo en memoria del mismo archivo proyectado creado por el juego (`open` y `mmap`).
   * Implementación de un bucle periódico cada 25 ms (`usleep(25000)`): compara la coordenada Y de la pelota con la de la raqueta y establece la acción oportuna para interceptar la bola.

4. **Integración en CMake (`CMakeLists.txt`):**
   * Incorporación del nuevo ejecutable mediante `add_executable(bot ...)` junto a sus fuentes dependientes (`Plano.cpp`, `Vector2D.cpp`, `Esfera.cpp`, `Raqueta.cpp`) y enlace con las librerías `glut GL GLU`.


## PRÁCTICA 4: Concurrencia, Arquitectura Cliente-Servidor (FIFOs e Hilos)

Objetivo

Separar el juego principal en dos procesos independientes (servidor y cliente), comunicándolos de forma bidireccional mediante dos tuberías con nombre (FIFO) y utilizando hilos (pthread) para gestionar la recepción concurrente de comandos sin bloquear la ejecución gráfica.

Tareas y Cambios Realizados

Separación en arquitectura Cliente-Servidor (MundoServidor, MundoCliente, servidor.cpp, cliente.cpp):

División de Mundo y tenis en dos ejecutables independientes: servidor (encargado de las físicas, colisiones y comunicación con logger) y cliente (encargado de la captura de teclado, renderizado espejo y comunicación por mmap con bot).
Eliminación de los ficheros originales (Mundo.h, Mundo.cpp, tenis.cpp) tras completar la separación.

Envío de coordenadas del Servidor al Cliente (FIFO 1):

Creación y apertura de la tubería /tmp/fifo_coord desde MundoServidor::Init() en modo escritura y desde MundoCliente::Init() en modo lectura.
Serialización y envío continuo en OnTimer() de las coordenadas de la pelota, ambas raquetas y los marcadores mediante sprintf() y write(), y reconstrucción en el cliente con read() y sscanf().

Envío de teclas del Cliente al Servidor mediante hilos (FIFO 2 y pthread):

Creación de la segunda tubería /tmp/fifo_teclas desde el cliente en modo escritura y apertura en modo lectura desde el servidor.
En MundoCliente::OnKeyboardDown(), envío de las pulsaciones de teclado (humanas y generadas por el bot) hacia el servidor.
En MundoServidor, creación de un hilo concurrente (pthread_create) ejecutando hilo_comandos() y RecibeComandosJugador() en bucle infinito para leer las teclas de forma bloqueante sin detener el motor gráfico ni las físicas.

Integración en CMake (CMakeLists.txt):

Sustitución del ejecutable tenis por los nuevos objetivos servidor y cliente, enlazando la biblioteca pthread junto a glut GL GLU en el servidor.
##  Compilación y Ejecución

### 1. Compilación (CMake + Make)
Ambos programas se compilan desde la carpeta `build`:
```bash
cd ~/Escritorio/practicas/sii-56965/workspace/build
make
