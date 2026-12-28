# Enemigos

Este documento reúne las reglas generales de activación, movimiento, ataque y recompensas de los enemigos, así como las fichas de los enemigos definidos.

## Generación de enemigos

Los enemigos pueden generarse de tres formas:

### Al entrar en una habitación no revelada

- Cuando el jugador entra en una habitación que todavía no había sido revelada y esta contiene el símbolo de enemigo, se genera inmediatamente un enemigo de la pila de enemigos en esa habitación.
- El jugador pierde inmediatamente 1 HP al encontrar al enemigo.
- Se inicia el combate de inmediato.

### Al revelar una habitación mediante Previsión o Previsión Lejana

- Cuando el jugador utiliza Previsión o Previsión Lejana para revelar una habitación sin desplazarse hasta ella y esta contiene el símbolo de enemigo, se genera inmediatamente un enemigo de la pila de enemigos en esa habitación.
- El jugador no pierde HP por esta generación.
- No se inicia el combate inmediatamente, ya que el jugador no se encuentra en esa habitación.

### Mediante el evento de activación del track de objetivos

- Cuando se activa el evento correspondiente del track de objetivos, se genera un enemigo de la pila de enemigos en la Cámara del Juez.
- Si el jugador se encuentra en la Cámara del Juez, entra inmediatamente en combate contra el enemigo generado.
- El jugador no pierde HP por esta generación, ya que la Cámara del Juez siempre está revelada.

El daño inmediato de 1 HP se aplica únicamente cuando el jugador descubre un enemigo al entrar en una habitación que aún no había sido revelada. No se aplica cuando el enemigo se genera al revelar una habitación a distancia ni cuando aparece en la Cámara del Juez mediante el track de objetivos.

## Reglas generales de activación

- Los enemigos se activan al cambiar de turno, antes de que el jugador lance sus nuevos dados.
- Cada enemigo se mueve hacia el jugador siguiendo el camino más corto disponible.
- La velocidad de activación indica la distancia máxima que puede recorrer el enemigo durante esa activación.
- Si existen varios caminos igualmente cortos, el enemigo puede escoger cualquiera de ellos.
- Si durante el movimiento alcanza una posición desde la que puede atacar al jugador, interrumpe su movimiento y realiza el ataque.
- Si termina todo su movimiento y el jugador está dentro de su rango de ataque, realiza el ataque.
- Si termina su movimiento y el jugador está fuera de su rango de ataque, no ataca durante esa activación.
- Los enemigos pueden atravesar habitaciones ocupadas por otros enemigos. La presencia de otros enemigos no bloquea ni modifica su ruta.
- Un enemigo puede terminar su movimiento en una habitación que ya esté ocupada por uno o varios enemigos, incluida la habitación del jugador.
- La configuración y exploración normal de la mazmorra garantizan que exista al menos un camino entre la posición de un enemigo y la del jugador; por tanto, no se contempla un comportamiento alternativo para enemigos sin ruta.

### Enemigos que comparten una habitación

- Cada enemigo conserva su propia ficha de estado: arquetipo, HP, defensa, valores de contraataque, velocidad, alcance y estado de activación.
- Compartir habitación no fusiona enemigos ni suma sus HP o estadísticas. Cada enemigo se mueve, ataca, recibe daño y puede ser derrotado individualmente.
- Para el combate, el jugador se enfrenta a un enemigo de la habitación cada vez. Al derrotarlo, se resuelve su recompensa y el siguiente enemigo que siga vivo en esa habitación permanece disponible para combatir.
- El movimiento puede atravesar habitaciones ocupadas y finalizar en ellas. Todos los enemigos que comparten una habitación siguen participando individualmente en la siguiente activación.
- Si varios enemigos atacan durante una misma activación, se aplica la regla de resolución simultánea indicada anteriormente.

## Tipos de ataque, alcance y movimiento

El tipo de ataque de activación determina tanto el valor de contraataque que utiliza el enemigo para causar daño como las condiciones de alcance que debe cumplir para atacar.

### Cuerpo a cuerpo

- Tiene rango 0.
- El enemigo solo puede atacar si comparte la misma casilla que el jugador.
- Si comienza su activación en la misma casilla que el jugador, ataca inmediatamente y mantiene su posición.

### A distancia

- Requiere línea de visión en línea recta hacia el objetivo y que este se encuentre dentro del rango indicado.
- Si el enemigo comienza su activación en la misma casilla que el jugador, se mueve una casilla alejándose del jugador y después intenta atacar desde esa nueva posición.
- Para realizar ese ataque desde la nueva posición, debe tener línea de visión válida y el jugador debe estar dentro de su rango.
- Si no tiene línea de visión válida, no puede atacar.

### Mágico

- Requiere un camino directo hasta el objetivo dentro de una distancia igual o inferior al rango indicado.
- El camino puede cambiar de dirección y no necesita ser una línea recta.
- No requiere línea de visión.
- Si el enemigo comienza su activación en la misma casilla que el jugador, ataca inmediatamente y mantiene su posición.

Los mismos conceptos de rango se aplican cuando el jugador ataca a los enemigos: el tipo de ataque determina las condiciones necesarias para alcanzar al objetivo.

## Resolución del daño de activación

- El ataque de activación determina cuál de los tres valores de contraataque del enemigo se utiliza: cuerpo a cuerpo, a distancia o mágico.
- El daño de ese contraataque se aplica automáticamente al jugador.
- El jugador no puede bloquear este daño.
- La activación ocurre antes de que el jugador lance sus nuevos dados, por lo que no puede utilizar esos dados para defenderse de estos ataques.
- Si varios enemigos pueden atacar durante la misma activación, todos sus ataques se resuelven simultáneamente y el daño se aplica en conjunto.
- Si por motivos de implementación o seguimiento es necesario procesar los ataques individualmente, se utiliza el orden de aparición de los enemigos. Este orden de procesamiento no permite al jugador reaccionar entre ataques.

## Contraataque durante el combate del jugador

Esta regla es distinta de la activación de enemigos descrita anteriormente. Cuando el jugador ataca a un enemigo, este realiza como máximo un contraataque durante esa ronda, incluso si el jugador utiliza más de un arma.

1. Se comparan los valores totales generados por los ataques cuerpo a cuerpo, a distancia y mágicos realizados por el jugador. Se elige el tipo que haya generado el valor más alto.
2. Si dos o más tipos generan el mismo valor, el enemigo utiliza el tipo cuyo valor de contraataque indicado en su ficha sea mayor.
3. Si los valores de contraataque también empatan, se elige el tipo que causaría más daño efectivo al jugador después de aplicar su defensa.
4. El daño del contraataque es el valor de contraataque elegido en la ficha del enemigo más el valor del dado de mayor valor utilizado en el ataque del jugador correspondiente.

Si el ataque del jugador derrota al enemigo, este no realiza el contraataque.

## Recompensas por derrotar enemigos

Todos los enemigos derrotados otorgan al jugador una recompensa. Al derrotar a un enemigo, el jugador debe escoger una de las siguientes opciones:

1. **Obtener 2 XP:** se añaden 2 puntos a la experiencia actual del jugador.
2. **Obtener equipo nuevo:** se toma la carta superior del mazo de equipo no descubierto.

Si el jugador escoge equipo nuevo:

- Roba la carta superior del mazo de equipo no descubierto y la revela.
- Decide si quiere equipar el equipo o descartarlo.
- Si decide descartarlo, coloca la carta en la pila de descarte de equipo.
- Si decide equiparlo, debe cumplir las reglas habituales para equipar equipo nuevo. Si el espacio correspondiente ya está ocupado, debe descartar el equipo que ocupa ese espacio para poder equipar la nueva carta.

La elección entre 2 XP y equipo nuevo corresponde al jugador cada vez que derrota a un enemigo.

## Enemigos básicos

Todos los enemigos de este primer grupo tienen 1 HP. Sus valores de contraataque indican el daño que causan al jugador cuando su ataque de activación corresponde al tipo indicado.

| Enemigo | Tipo | HP | Defensa | Contraataque cuerpo a cuerpo | Contraataque a distancia | Contraataque mágico | Velocidad de activación | Ataque de activación | Rango de ataque |
|---|---|---:|---:|---:|---:|---:|---:|---|---:|
| Esqueleto Guerrero | Básico | 1 | 5 | 2 | 1 | 1 | 2 | Cuerpo a cuerpo | 0 |
| Esqueleto Arquero | Básico | 1 | 4 | 1 | 2 | 1 | 3 | A distancia | 2 |
| Esqueleto Hechicero | Básico | 1 | 4 | 1 | 1 | 2 | 2 | Mágico | 3 |
| Esqueleto Guardián | Básico | 1 | 6 | 2 | 1 | 1 | 2 | Cuerpo a cuerpo | 0 |
| Necrófago | Básico | 1 | 5 | 2 | 1 | 2 | 2 | Cuerpo a cuerpo | 0 |
| Espectro | Básico | 1 | 4 | 2 | 2 | 2 | 4 | Mágico | 2 |
| Esqueleto Lancero | Básico | 1 | 4 | 2 | 2 | 1 | 2 | A distancia | 1 |
| Banshee | Básico | 1 | 5 | 1 | 2 | 2 | 4 | A distancia | 3 |
| Brujo Corrupto | Básico | 1 | 4 | 1 | 1 | 3 | 2 | Mágico | 2 |

## Notas de interpretación

- **Velocidad de activación** es la distancia máxima de movimiento del enemigo durante su activación; no representa puntos de movimiento que pueda distribuir libremente.
- **Ataque de activación** determina el tipo de ataque que intenta realizar el enemigo y, por tanto, qué valor de contraataque utiliza.
- **Rango de ataque** se interpreta de acuerdo con el tipo de ataque: rango 0 y misma casilla para cuerpo a cuerpo; línea recta y línea de visión para distancia; camino directo, posiblemente con cambios de dirección y sin necesidad de línea de visión, para magia.
