# Informe del equipo: hielo

Integrantes: Juan Jose Cardenas, Camila Araujo, Mariana Gonzales, Marcela Ocampo

## 1. El mundo

En **La pista de hielo** (`hielo`), Pixie debe llegar desde la entrada (`E`) hasta la salida (`S`) deslizándose en línea recta hasta chocar o frenar, contando con un número limitado de impulsos[cite: 15].

* **Estado:** es un diccionario con la clave `"camino"`, que guarda la lista ordenada de casillas donde Pixie ha frenado (por ejemplo, `{"camino": [(7, 1), (1, 1), (1, 4)]}`), siendo la última casilla su posición actual[cite: 15].
* **Decisión:** es una tupla `(direccion, casilla_destino)` (por ejemplo, `("norte", (1, 4))`), que representa tomar impulso en una dirección (`"norte"`, `"este"`, `"sur"`, `"oeste"`) hasta frenar en `casilla_destino`[cite: 15].
* **Reglas del mundo:** Pixie solo frena al chocar con una roca (`#`) o con la baranda de la pista (o al detenerse en una casilla donde ya frenó según `opciones`); si pasa o frena en un hueco de agua (`O`), se hunde (`viola` reporta `"se hundió en el agua"`); además, si no llega a la salida cuando se agotan los impulsos o no le quedan deslizamientos válidos, la rama falla[cite: 15].


## 2. El árbol a mano

![Árbol del nivel 1](arbol_nivel1.jpg)

Nodos sin contar la raíz: [número contado en tu árbol]. Pasos de la generación 2 en el nivel 1: [número de pasos de G2 en nivel 1].



## 3. Las reglas

**Regla 1.** Si, tras frenar en la casilla de destino (distinta de la salida), Pixie no queda alineado en fila o columna con la salida y le quedan menos de 2 impulsos después de este deslizamiento, entonces esa decisión no lleva a ninguna solución[cite: 15].

Por qué es verdadera: cada deslizamiento consume 1 impulso y, si la casilla donde Pixie frena no está en la misma fila ni en la misma columna que la salida, necesita al menos 1 impulso para alinearse con ella y al menos otro impulso adicional para llegar y frenar sobre ella (al menos 2 impulsos en total)[cite: 15]. Si le quedan menos de 2 impulsos tras el movimiento actual, es imposible llegar a la salida antes de quedarse sin impulsos.
En `probar_regla.py hielo` (nivel 3): 

**Regla 2.** Si la casilla de destino donde Pixie frena pertenece a los huecos de agua (`caso["agua"]`), entonces esa decisión no lleva a ninguna solución

Por qué es verdadera: en la pista de hielo, si Pixie pisa o frena en un hueco de agua, se hunde y el estado queda inválido (`"se hundió en el agua"`), por lo que ningún camino que pase por ese destino puede alcanzar la salida de forma válida[cite: 15].


## 4. La tabla

```text
nivel  generacion                   soluciones    pasos  tropiezos   deduce   poda
1      Generación 1 · a ciegas               1       79         33        0      0
1      Generación 2 · con hilo               1        9          8        0      0
1      Generación 3 · sin nombre             1        7          5        0      3
2      Generación 1 · a ciegas               1      114         53        0      0
2      Generación 2 · con hilo               1       14         12        0      0
2      Generación 3 · sin nombre             1       13         11        0      1
3      Generación 1 · a ciegas               1      334        157        0      0
3      Generación 2 · con hilo               1       19         13        0      0
3      Generación 3 · sin nombre             1       17          6        0      6
4      Generación 1 · a ciegas               1      769        360        0      0
4      Generación 2 · con hilo               1       55         53        0      0
4      Generación 3 · sin nombre             1       38         19        0     21


## 5. Lo que salió mal

La regla 1 nos costo mucho hacerla por que no sabiamos que era lo que teniamos que poner exactamente,la IA no nos ayudaba tampoco por que no le subiamos los archivos correctos pero gracias a una explicacion del profe carlos y la idea de la regla lo pudimos resolver 
