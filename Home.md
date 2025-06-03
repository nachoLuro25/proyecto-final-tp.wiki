# Propuesta del Proyecto - Cycle Wars

## Profesor
**Pablo Jasinski**

## Integrantes del Grupo
- Ignacio Vildozo
- Ramiro Magallanes

---

## 1. INTRODUCCIÓN

### 1.1 Objetivo
El objetivo del proyecto es desarrollar un videojuego estilo arcade en 2D inspirado en el famoso juego Tron, donde los jugadores controlan motos que dejan un haz de luz a su paso, y deben evitar chocar contra los haz de luz de los demás jugadores. El juego se desarrollará utilizando Java junto con el framework LibGDX.

El enfoque principal del proyecto será implementar la opción de multijugador en red, aplicando conocimientos de programación de redes (usando UDP, TCP o ambos) para que los jugadores puedan enfrentarse entre sí en partidas en línea, sin necesidad de compartir la misma computadora.

### 1.2 Alcance
**Alcance mínimo:**
- Un modo de juego 1v1 funcional con conexión en red.
- Jugabilidad básica: movimiento de motos, colisiones con haz de luz y eliminación del jugador que choque.
- Interfaz visual simple y funcional, con estilo retro arcade.
- Menú de inicio y menú de fin de partida.

**Alcance deseable:**
- Efectos visuales más avanzados (explosiones, animaciones de luz, etc.).

---

## 2. DESCRIPCIÓN DE LA PROPUESTA

### 2.1 Concepto y Trama del Juego
El juego se basa en un entorno cerrado donde los jugadores controlan motos de luz. El objetivo es sobrevivir más tiempo que el oponente evitando colisiones con muros, bordes del mapa y rastros de luz. Se enfoca en reflejos, estrategia de movimiento y precisión.

![Captura de pantalla 2025-06-02 143005](https://github.com/user-attachments/assets/be3910c4-453a-4107-9326-ad1683a71561)

### 2.2 Vista y Aspecto Gráfico
El juego tendrá una vista cenital (top-down). Los elementos estarán representados en gráficos 2D, con énfasis en los colores brillantes y contrastantes de las motos y sus rastros.
El fondo del mapa será oscuro o negro, y cada jugador tendrá un color distintivo (por ejemplo, azul, rojo, verde o amarillo). La estética general del juego buscará transmitir una sensación de “ciberespacio retro”.

![tron 2](https://github.com/user-attachments/assets/63509678-7965-4ddb-b1fc-831939659d1b)

### 2.3 Controles del Juego
- Movimiento: W, A, S, D o flechas del teclado ← ↑ → ↓. Cada uno utiliza: W/↑ para ir hacia arriba, A/← para ir hacia la izquierda, S/↓ para ir hacia abajo y D/→ para ir hacia la derecha.
- Iniciar partida / confirmar: Enter.
- Salir / ir atrás / volver al menú: Esc.
- Activar habilidad especial: C.

### 2.4 Interfaz de Menús / HUD
#### Menú principal: 
- Botón Jugar: para comenzar a jugar.  
- Botón Configuración: para configuraciones del juego como volumen o brillo.
- Salir: para cerrar el juego.
#### Menú de espera: 
- Esperando la conexión con otro jugador.
#### Menú de elección de personajes:
- Cada jugador selecciona su personaje.
#### Menú de fin de partida:
- Aparece la opción de jugar de nuevo o salir del juego.
#### HUD: 
- Color del jugador, jugadores vivos, habilidad especial activa.

### 2.5 Mecánicas de Juego
- Movimiento continuo: La moto avanza automáticamente en la dirección actual.
- Habilidad especial: Cada color de moto tendrá una habilidad que podrá activar en cualquier momento una sola vez por partida
- Rastro de luz permanente: Cada moto deja una estela que permanece en el campo de juego.
- Colisión/eliminación: Si una moto choca contra una estela o un límite del mapa, queda eliminada.
- Victoria: El jugador que queda en pie gana la ronda.

### 2.6 Reglas y Objetivos
- Evitar colisiones: El principal objetivo es evitar chocar con cualquier obstáculo.
- Eliminar a un oponente: Usar el propio rastro de luz como arma para encerrar al rival.
- Sobrevivir: Ser el último jugador en pie para ganar la partida.

### 2.7 Diseño de Mapas
- Un mapa principal cerrado (rectángulo o cuadrado) para batallas.
- Opcionalmente: mapas con obstáculos, zonas estrechas, o mapas más amplios.

### 2.8 Personajes y Elementos del Juego

**Personajes:**
Habrá un total de 4 personajes distintos que se distinguen por su color y habilidad especial la cual podrán utilizar una vez sola por partida.

- Azul: Su habilidad le permitirá moverse a una velocidad superior por un límite de tiempo determinado, ideal para poner en apuros a tu rival.
- Amarillo: Podrá volverse invisible por un breve periodo, ideal para escapar en un lugar lleno de estelas.
- Rojo: Al activar su habilidad genera una poderosa explosión que destruye cualquier tipo de estela, útil para abrir caminos.
- Verde: Al activar su habilidad desata una ola de confusión que invierte los controles del oponente por un breve periodo.

**Elementos:**
- Mapa cerrado.
- Estelas permanentes hasta el fin de la ronda.

---

## 3. MULTIJUGADOR

**Descripción:** El objetivo principal del proyecto será la implementación del modo multijugador en red. Los jugadores podrán conectarse desde distintas computadoras, a través de una red local.

**Modo de juego:**  
- 1v1 Online: Dos jugadores se enfrentan en tiempo real.

---

## 4. APORTES
**Este proyecto destaca principalmente por su implementación de juego en línea multijugador. Aunque basado en una mecánica simple y conocida, el desafío estará en lograr una experiencia fluida y estable entre distintos jugadores conectados por red.**
- Implementación de redes en tiempo real.
- Sincronización de estados entre clientes.
- Aprendizaje práctico de protocolos TCP y/o UDP.
- Aplicación de LibGDX para desarrollo gráfico y de lógica de juego.
