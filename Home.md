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
- Vista cenital (top-down).
- Gráficos 2D con colores brillantes y fondo oscuro.
- Estética de “ciberespacio retro”.

### 2.3 Controles del Juego
- Movimiento: W, A, S, D o flechas del teclado.
- Iniciar partida / confirmar: Enter.
- Salir / volver al menú: Esc.
- Activar habilidad especial: C.

### 2.4 Interfaz de Menús / HUD
- Menú principal: Jugar, Configuración, Salir.
- Menú de espera: conexión con otro jugador.
- Menú de elección de personajes.
- Menú de fin de partida.
- HUD: color del jugador, jugadores vivos, habilidad especial activa.

### 2.5 Mecánicas de Juego
- Movimiento continuo de la moto.
- Habilidad especial (una por partida).
- Rastro de luz permanente.
- Colisión = eliminación.
- El último en pie gana.

### 2.6 Reglas y Objetivos
- Evitar colisiones.
- Usar el rastro como arma.
- Sobrevivir más tiempo que el oponente.

### 2.7 Diseño de Mapas
- Un mapa cerrado básico.
- Posibles variaciones: obstáculos, zonas estrechas, mapas grandes.

### 2.8 Personajes y Elementos del Juego

**Personajes (con habilidad única por partida):**
- Azul: velocidad extra temporal.
- Amarillo: invisibilidad temporal.
- Rojo: explosión que borra estelas.
- Verde: invierte controles del rival.

**Elementos:**
- Mapa cerrado.
- Estelas permanentes hasta el fin de la ronda.

---

## 3. MULTIJUGADOR

**Objetivo:** Implementación de partidas en red entre jugadores desde distintas computadoras por red local.

**Modo de juego principal:**  
- 1v1 Online en tiempo real.

---

## 4. APORTES

- Juego en línea multijugador.
- Sincronización entre clientes.
- Implementación práctica de redes (TCP y/o UDP).
- Aplicación del framework LibGDX para gráficos y lógica de juego.
