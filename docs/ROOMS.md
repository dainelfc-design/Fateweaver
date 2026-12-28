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

## Reglas generales de combate y enemigos en habitaciones

- Cuando una habitación se revela y su interacción genera un enemigo, inicialmente se genera un solo enemigo en esa posición.
- Una habitación puede llegar a contener varios enemigos si, durante la activación, otros enemigos se desplazan y terminan su movimiento en ella. Esto también puede ocurrir en la habitación ocupada por el jugador.
- Si el jugador comienza su turno en una habitación que contiene uno o más enemigos, debe decidir al inicio del turno si combate o si no combate.
- **Si decide combatir**, debe seleccionar uno de los enemigos que se encuentran en su habitación y al que pueda atacar cuerpo a cuerpo o mediante un ataque mágico. No puede atacar a distancia a un enemigo que comparte su misma habitación. Si solo tiene armas a distancia equipadas, no puede iniciar el combate contra los enemigos que están en su habitación.
- **Si decide no combatir**, puede interactuar con la habitación en la que se encuentra, si tiene una interacción disponible, y también puede moverse normalmente gastando dados de movimiento. Esta decisión inicial no le impide iniciar un combate más adelante durante el mismo turno.
- Si el jugador interactúa con la habitación y permanece en ella, puede iniciar un combate después de resolver la interacción, seleccionando el meeple de un enemigo de esa habitación. Por ejemplo, puede utilizar la Fuente de la Vida para curarse y después iniciar un combate. Para hacerlo, debe haber elegido no combatir al comienzo del turno.
- Si el jugador entra mediante movimiento en una habitación ocupada por uno o más enemigos, entra automáticamente en combate. El movimiento se interrumpe y debe seleccionar un enemigo al que pueda atacar con sus armas y dentro del rango correspondiente.
- Cuando el jugador derrota a un enemigo y todavía tiene dados disponibles, puede decidir terminar el turno o continuar combatiendo contra otro enemigo. Si decide terminar el turno, pierde los dados que le queden disponibles.
- Si decide continuar el combate, debe seleccionar otro enemigo que se encuentre en la misma habitación que el jugador o dentro del rango de ataque de sus armas. La selección debe respetar el tipo y el alcance del ataque disponible; por ejemplo, un ataque a distancia no puede dirigirse contra un enemigo que comparte la habitación del jugador.

## Interacciones

### Buscar

Buscar es una interacción que permite recuperar equipo de la pila de descarte de equipo.

- El jugador agota un dado para tomar una carta de equipo de la pila de descarte de equipo y equiparla en un espacio disponible.
- Si no hay un espacio disponible para ese equipo, el jugador debe descartar el equipo que tenga equipado ocupando el espacio correspondiente para poder equipar el nuevo equipo.
- El equipo recuperado debe quedar equipado; no se toma para mantenerlo sin equipar.

### Teletransportación

- Agota un dado de cualquier color con valor 3 o menos para teletransportarte a cualquier habitación cuyo estado sea **revelada**.
- No se puede elegir como destino la habitación que contiene el portal desde el que se inicia la teletransportación.
- Se puede elegir una habitación que contenga cualquier cantidad de enemigos.
- Si el destino tiene una trampa activa, se resuelve la prueba de esa trampa.
- Si el destino tiene uno o más enemigos, se entra automáticamente en combate. Si hay varios enemigos en esa habitación, el jugador elige con cuál enfrentarse; ese será el enemigo con el que interactuará durante ese turno.
- La teletransportación no consume ni cuenta como puntos de movimiento.

### Fuente de curación

- Agota cualquier dado para recuperar 2 HP.
- Si el dado agotado es rojo y tiene valor 4 o más, recupera 3 HP en su lugar.
- Nunca se puede superar el HP máximo del jugador.
- La interacción está siempre disponible. Puede utilizarse varias veces durante el mismo turno, tantas veces como dados que cumplan el requisito decida gastar el jugador. Cada activación requiere agotar el dado correspondiente.

### Previsión Lejana

- Agota dos dados azules, de cualquier valor, para revelar cualquier habitación que todavía no haya sido revelada, sin importar su ubicación.
- Si la habitación revelada contiene un enemigo, se genera un enemigo aleatorio en la posición de esa habitación.
- Si la habitación revelada contiene una trampa, no se realiza su prueba de activación al revelarla. La trampa queda activa y deberá resolverse normalmente si el jugador entra posteriormente en esa habitación.
- Las interacciones normales de la habitación quedan disponibles cuando el jugador la visite.
- Esta interacción revela habitaciones a cualquier distancia; funciona como la acción de Previsión para revelar una habitación adyacente, pero no está limitada a habitaciones adyacentes.

### Destino Mortal

- Agota dos dados cualesquiera con valor 4 o más cada uno para eliminar a un enemigo normal que esté activo en cualquier habitación.
- Al eliminarlo, el jugador obtiene la recompensa correspondiente por derrotarlo.
- No puede utilizarse contra enemigos de élite ni contra el Juez.
- Solo elimina a un enemigo por activación. Si hay varios enemigos en la misma habitación, el jugador elige cuál es el objetivo.
- Puede utilizarse varias veces durante el mismo turno, siempre que el jugador pueda pagar el coste de cada activación.

### Convertidor de destino

- Paga 2 HP para relanzar uno de tus dados agotados y activarlo con el nuevo valor obtenido.
- Puede utilizarse incluso sobre un dado que no haya formado parte de una combinación al comienzo del turno.
- No se puede utilizar si al jugador le quedan 2 HP o menos antes de pagar el coste.
- Puede utilizarse varias veces durante el mismo turno, siempre que el jugador tenga HP suficiente para pagar cada activación.

### Forzar destino

- Paga 4 XP para revelar dos cartas de equipo de la pila de equipos no descubiertos, elegir una y descartar la otra.
- La interacción no se puede realizar si la pila de equipos no descubiertos está vacía o contiene una sola carta.
- Equipar el equipo elegido es opcional. El jugador puede descartarlo y conservar el equipo que ya tiene.
- Si decide equiparlo y el espacio correspondiente está ocupado, debe descartar el equipo que ocupa ese espacio para poder colocar el nuevo.
- El jugador puede decidir descartar ambos equipos revelados sin equipar ninguno, sin necesidad de comprobar si tiene espacios disponibles.
- Cuando la pila de equipos no descubiertos se agota, permanece agotada. No se vuelve a barajar ni reponer; las cartas de equipo estarán en la pila de descarte y podrán recuperarse mediante la interacción Buscar.

### Revertir el destino

- Agota dos dados cualesquiera con valor 4 o más cada uno para retroceder el marcador del track de tiempo un espacio.
- Esta acción retrocede el marcador de turno, pero no deshace la tirada ni obliga a volver a lanzar los dados. El jugador permanece en el mismo turno en curso.
- El estado del jugador no se modifica al retroceder: conserva sus HP, XP, dados, equipo y demás estados actuales.
- Si el espacio al que se retrocede contiene un evento de generación o activación, ese evento se ejecuta nuevamente. Por ejemplo, si en ese turno se había generado un enemigo, se genera otro enemigo; si correspondía activar enemigos, el evento de activación se vuelve a ejecutar.
- Si al retroceder se vuelve a un turno anterior al que activó un fortalecimiento, el fortalecimiento activo pasa a ser el que corresponda al último fortalecimiento activo anterior en el track.
- Si el espacio al que se retrocede está marcado como un evento de fortalecimiento, no se activa un fortalecimiento nuevo por ese retroceso. El fortalecimiento global siempre comprueba cuál es el último fortalecimiento activo señalado en el track.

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

### Habitación 2 — Cámara de Recuperación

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

### Habitación 4 — Cámara de los Portales

- **Entrada sur:** No
- **Entrada norte:** Sí
- **Entrada este:** Sí
- **Entrada oeste:** Sí
- **Interacción principal:** Teletransportación.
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

### Habitación 8 — Fuente de la Vida

- **Entrada sur:** No
- **Entrada norte:** Sí
- **Entrada este:** Sí
- **Entrada oeste:** Sí
- **Interacción principal:** Fuente de curación.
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

### Habitación 11 — Observatorio del Porvenir

- **Entrada sur:** Sí
- **Entrada norte:** No
- **Entrada este:** No
- **Entrada oeste:** Sí
- **Interacción principal:** Previsión Lejana.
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

### Habitación 16 — Cámara de la Muerte Súbita

- **Entrada sur:** Sí
- **Entrada norte:** No
- **Entrada este:** No
- **Entrada oeste:** Sí
- **Interacción principal:** Destino Mortal.
- **Interacción secundaria:** Ninguna.

### Habitación 17 — Altar del Intercambio Vital

- **Entrada sur:** Sí
- **Entrada norte:** Sí
- **Entrada este:** Sí
- **Entrada oeste:** Sí
- **Interacción principal:** Convertidor de destino.
- **Interacción secundaria:** Ninguna.

### Habitación 18 — Cámara del Devorador

- **Entrada sur:** Sí
- **Entrada norte:** Sí
- **Entrada este:** Sí
- **Entrada oeste:** Sí
- **Interacción principal:** Sacar un enemigo aleatorio de la pila de enemigos y activarlo en la posición de esta habitación.
- **Interacción secundaria:** Buscar.

### Habitación 19 — Forja del Destino

- **Entrada sur:** No
- **Entrada norte:** Sí
- **Entrada este:** Sí
- **Entrada oeste:** Sí
- **Interacción principal:** Forzar destino.
- **Interacción secundaria:** Ninguna.

### Habitación 20 — Santuario del Retorno

- **Entrada sur:** Sí
- **Entrada norte:** Sí
- **Entrada este:** Sí
- **Entrada oeste:** Sí
- **Interacción principal:** Revertir el destino.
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
