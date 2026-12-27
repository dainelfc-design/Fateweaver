# Habitaciones y mazmorra

## Distribución de habitaciones por entradas

El conjunto disponible contiene 20 cartas de habitaciones normales. Cada carta tiene una configuración fija de entradas:

| Cantidad de entradas | Orientación de las entradas | Cantidad de habitaciones |
|---:|---|---:|
| 2 | Sur + Este | 2 |
| 2 | Sur + Oeste | 2 |
| 3 | Norte + Este + Oeste | 4 |
| 3 | Sur + Norte + Este | 4 |
| 4 | Norte + Sur + Este + Oeste | 8 |
| **Total** | | **20** |

## Distribución por tipo de habitación

Los tipos se distribuyen dentro de cada configuración de entradas según la siguiente proporción fija. Esta distribución se aplica a las 20 fichas individuales que aparecen más abajo.

| Entradas y orientación | Trampas | Enemigos | Solo interacción | Total |
|---|---:|---:|---:|---:|
| Sur + Este (2 entradas) | 1 | 0 | 1 | 2 |
| Sur + Oeste (2 entradas) | 0 | 1 | 1 | 2 |
| Norte + Este + Oeste (3 entradas) | 1 | 1 | 2 | 4 |
| Sur + Norte + Este (3 entradas) | 1 | 2 | 1 | 4 |
| Norte + Sur + Este + Oeste (4 entradas) | 3 | 2 | 3 | 8 |
| **Total** | **6** | **6** | **8** | **20** |

La selección aleatoria de habitaciones debe seleccionar fichas completas. Las entradas, el nombre y las interacciones de cada habitación son propiedades fijas y no se vuelven a sortear por separado.

## Reglas generales de las interacciones

- **Habitaciones con trampas:** la interacción principal es la activación de la trampa indicada en la ficha. La interacción secundaria siempre es intentar desactivar esa misma trampa.
- **Habitaciones con enemigos:** la interacción principal consiste en sacar un enemigo aleatorio de la pila de enemigos y activarlo en la posición de esa habitación. La habitación no determina qué enemigo aparece. La interacción secundaria de todas estas habitaciones es **Buscar**.
- **Habitaciones de solo interacción:** tienen una interacción principal propia. No tienen interacción secundaria.
- Una habitación conserva sus propiedades aunque no sea seleccionada para una partida.

## Interacciones

### Buscar

Buscar es una interacción que permite recuperar equipo de la pila de descarte de equipo.

- El jugador agota un dado para tomar una carta de equipo de la pila de descarte de equipo y equiparla en un espacio disponible.
- Si no hay un espacio disponible para ese equipo, el jugador debe descartar el equipo que tenga equipado ocupando el espacio correspondiente para poder equipar el nuevo equipo.
- El equipo recuperado debe quedar equipado; no se toma para mantenerlo sin equipar.

## Trampas

Cada trampa tiene una prueba que se resuelve al activarse y una interacción independiente para intentar desactivarla. Superar la prueba de activación no implica que la trampa quede desactivada.

| Trampa | Prueba para superar la activación | Éxito | Fallo | Dado para desactivar |
|---|---|---|---|---|
| Dardos | Un dado verde de cualquier valor, o un dado de cualquier otro color con valor 4 o más. | Supera la prueba. | Sufre 3 de daño. | Un dado verde con valor 4 o más. |
| Bola de fuego | Un dado azul de cualquier valor, o un dado de cualquier color con valor 4 o más. | Supera la prueba. | Sufre 3 de daño. | Un dado azul con valor 4 o más. |
| Roca rodante | Un dado rojo de cualquier valor, o un dado de cualquier color con valor 4 o más. | Supera la prueba. | Sufre 3 de daño. | Un dado rojo con valor 4 o más. |
| Foso de púas | Un dado de cualquier color con valor 4 o más. | Supera la prueba. | Sufre 2 de daño. | Cualquier dado con valor 5 o más. |
| Derrumbe | Cualquier dado con valor 4 o más. | Supera la prueba. | El turno termina inmediatamente, sin importar cuántos dados queden. | Cualquier dado con valor 4 o más. |
| Inestabilidad del destino | Cualquier dado con valor 4 o más. | Supera la prueba. | Sufre 3 de daño o agota 2 dados cualesquiera. | Cualquier dado con valor 5 o más. |

### Reglas generales de las trampas

- Si el jugador supera la prueba de activación, evita la consecuencia negativa de esa activación, pero la trampa permanece activa.
- Si la trampa no ha sido desactivada, volver a entrar en esa habitación obliga al jugador a enfrentar nuevamente la prueba de la trampa.
- La interacción para desactivar la trampa es independiente de la prueba de activación.
- Cada trampa solo puede desactivarse una vez.
- Cuando el jugador consigue desactivar una trampa, obtiene como recompensa un objeto o experiencia.
- Una vez desactivada, la trampa deja de activarse al entrar en la habitación y ya no ofrece ninguna interacción. No se puede volver a intentar desactivarla ni obtener otra recompensa de ella.

### Notas de reglas

- En las trampas de Dardos, Bola de fuego y Roca rodante, el color indicado permite superar la prueba con cualquier valor; los otros colores requieren un valor de 4 o más.
- En la Inestabilidad del destino, el jugador elige entre recibir 3 de daño o agotar 2 dados cualesquiera cuando falla la prueba.
- La recompensa por desactivar una trampa se obtiene una sola vez, al conseguir desactivarla.

## Catálogo de las 20 habitaciones

Las siguientes fichas constituyen el catálogo fijo de habitaciones normales. Los nombres son identificadores temáticos; las entradas y las interacciones indicadas son las propiedades que se seleccionan juntas al preparar una partida.

### Habitación 1 — Cámara de los Dardos

- **Entrada sur:** Sí
- **Entrada norte:** No
- **Entrada este:** Sí
- **Entrada oeste:** No
- **Interacción principal:** Trampa — Dardos.
- **Interacción secundaria:** Desactivar trampa — Dardos.

### Habitación 2 — Galería del Eco

- **Entrada sur:** Sí
- **Entrada norte:** No
- **Entrada este:** Sí
- **Entrada oeste:** No
- **Interacción principal:** Buscar.
- **Interacción secundaria:** Ninguna.

### Habitación 3 — Vestíbulo del Guardián Errante

- **Entrada sur:** Sí
- **Entrada norte:** No
- **Entrada este:** No
- **Entrada oeste:** Sí
- **Interacción principal:** Sacar un enemigo aleatorio de la pila de enemigos y activarlo en la posición de esta habitación.
- **Interacción secundaria:** Buscar.

### Habitación 4 — Sala de las Voces

- **Entrada sur:** No
- **Entrada norte:** Sí
- **Entrada este:** Sí
- **Entrada oeste:** Sí
- **Interacción principal:** Interacción por definir.
- **Interacción secundaria:** Ninguna.

### Habitación 5 — Cámara de la Llama Azul

- **Entrada sur:** No
- **Entrada norte:** Sí
- **Entrada este:** Sí
- **Entrada oeste:** Sí
- **Interacción principal:** Trampa — Bola de fuego.
- **Interacción secundaria:** Desactivar trampa — Bola de fuego.

### Habitación 6 — Cruce del Acechador

- **Entrada sur:** Sí
- **Entrada norte:** Sí
- **Entrada este:** Sí
- **Entrada oeste:** No
- **Interacción principal:** Sacar un enemigo aleatorio de la pila de enemigos y activarlo en la posición de esta habitación.
- **Interacción secundaria:** Buscar.

### Habitación 7 — Cámara del Derrumbe

- **Entrada sur:** Sí
- **Entrada norte:** Sí
- **Entrada este:** Sí
- **Entrada oeste:** Sí
- **Interacción principal:** Trampa — Derrumbe.
- **Interacción secundaria:** Desactivar trampa — Derrumbe.

### Habitación 8 — Galería de los Pasos

- **Entrada sur:** No
- **Entrada norte:** Sí
- **Entrada este:** Sí
- **Entrada oeste:** Sí
- **Interacción principal:** Interacción por definir.
- **Interacción secundaria:** Ninguna.

### Habitación 9 — Sala del Vigía

- **Entrada sur:** No
- **Entrada norte:** Sí
- **Entrada este:** Sí
- **Entrada oeste:** Sí
- **Interacción principal:** Sacar un enemigo aleatorio de la pila de enemigos y activarlo en la posición de esta habitación.
- **Interacción secundaria:** Buscar.

### Habitación 10 — Cámara de las Púas

- **Entrada sur:** Sí
- **Entrada norte:** Sí
- **Entrada este:** Sí
- **Entrada oeste:** No
- **Interacción principal:** Trampa — Foso de púas.
- **Interacción secundaria:** Desactivar trampa — Foso de púas.

### Habitación 11 — Refugio Quebrado

- **Entrada sur:** Sí
- **Entrada norte:** No
- **Entrada este:** No
- **Entrada oeste:** Sí
- **Interacción principal:** Interacción por definir.
- **Interacción secundaria:** Ninguna.

### Habitación 12 — Cámara del Cazador

- **Entrada sur:** Sí
- **Entrada norte:** Sí
- **Entrada este:** Sí
- **Entrada oeste:** Sí
- **Interacción principal:** Sacar un enemigo aleatorio de la pila de enemigos y activarlo en la posición de esta habitación.
- **Interacción secundaria:** Buscar.

### Habitación 13 — Sala del Destino Inestable

- **Entrada sur:** No
- **Entrada norte:** Sí
- **Entrada este:** Sí
- **Entrada oeste:** Sí
- **Interacción principal:** Trampa — Inestabilidad del destino.
- **Interacción secundaria:** Desactivar trampa — Inestabilidad del destino.

### Habitación 14 — Cruce de la Sombra

- **Entrada sur:** Sí
- **Entrada norte:** Sí
- **Entrada este:** Sí
- **Entrada oeste:** No
- **Interacción principal:** Sacar un enemigo aleatorio de la pila de enemigos y activarlo en la posición de esta habitación.
- **Interacción secundaria:** Buscar.

### Habitación 15 — Cámara de la Roca Rodante

- **Entrada sur:** Sí
- **Entrada norte:** Sí
- **Entrada este:** Sí
- **Entrada oeste:** Sí
- **Interacción principal:** Trampa — Roca rodante.
- **Interacción secundaria:** Desactivar trampa — Roca rodante.

### Habitación 16 — Galería del Umbral

- **Entrada sur:** Sí
- **Entrada norte:** No
- **Entrada este:** No
- **Entrada oeste:** Sí
- **Interacción principal:** Interacción por definir.
- **Interacción secundaria:** Ninguna.

### Habitación 17 — Sala de los Susurros

- **Entrada sur:** Sí
- **Entrada norte:** Sí
- **Entrada este:** Sí
- **Entrada oeste:** Sí
- **Interacción principal:** Interacción por definir.
- **Interacción secundaria:** Ninguna.

### Habitación 18 — Cámara del Devorador

- **Entrada sur:** Sí
- **Entrada norte:** Sí
- **Entrada este:** Sí
- **Entrada oeste:** Sí
- **Interacción principal:** Sacar un enemigo aleatorio de la pila de enemigos y activarlo en la posición de esta habitación.
- **Interacción secundaria:** Buscar.

### Habitación 19 — Sala del Silencio

- **Entrada sur:** No
- **Entrada norte:** Sí
- **Entrada este:** Sí
- **Entrada oeste:** Sí
- **Interacción principal:** Interacción por definir.
- **Interacción secundaria:** Ninguna.

### Habitación 20 — Cámara del Último Hilo

- **Entrada sur:** Sí
- **Entrada norte:** Sí
- **Entrada este:** Sí
- **Entrada oeste:** Sí
- **Interacción principal:** Interacción por definir.
- **Interacción secundaria:** Ninguna.

## Comprobación del catálogo

| Configuración de entradas | Trampas | Enemigos | Solo interacción | Total |
|---|---:|---:|---:|---:|
| Sur + Este | 1 | 0 | 1 | 2 |
| Sur + Oeste | 0 | 1 | 1 | 2 |
| Norte + Este + Oeste | 1 | 1 | 2 | 4 |
| Sur + Norte + Este | 1 | 2 | 1 | 4 |
| Norte + Sur + Este + Oeste | 3 | 2 | 3 | 8 |
| **Total** | **6** | **6** | **8** | **20** |
