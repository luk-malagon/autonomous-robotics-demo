# Sistemas robóticos autónomos

**Demo de portafolio con información limitada.**

Entorno virtual para explorar cómo un robot planifica y ejecuta una ruta hacia una meta cuando hay obstáculos en el mapa.

## Cómo probarlo

Descarga o clona el repositorio y abre [index.html](./index.html) en un navegador. El mapa y los controles se ejecutan localmente con HTML, CSS y JavaScript.

1. Activa **Editar obstáculos** y marca una casilla de la ruta prevista. Observa cómo se actualiza el recorrido.
2. Elige **Mover la meta** y selecciona una casilla libre. Pulsa **Un paso** para observar cómo cambian la orientación y las lecturas virtuales de proximidad.
3. Pulsa **Iniciar misión** para recorrer la ruta. Para probar un caso sin salida, pulsa **Volver al inicio**, coloca la meta lejos de la esquina inicial y bloquea las dos casillas contiguas al robot. Pulsa **Iniciar misión** y lee el estado de la misión.

## Implementación y alcance

La demo usa búsqueda en anchura sobre una cuadrícula de ocho por ocho con movimientos en cuatro direcciones. Con el mapa disponible, calcula una ruta con el menor número de pasos. El visor muestra el estado de las casillas adyacentes respecto a la orientación del robot y registra el número de movimientos.

## Ampliación propuesta para la maestría

Evaluar si un modelo que ajusta el peso de distintas señales de proximidad mejora la navegación de un robot virtual cuando parte de la información sensorial pierde calidad. Comparar misiones completadas, colisiones y tiempo de recorrido.
