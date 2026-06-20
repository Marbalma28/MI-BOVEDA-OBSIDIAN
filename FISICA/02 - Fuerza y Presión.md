---
tags: [fisica, cbc, hidrostatica]
---

# 02 - Fuerza y Presión

⬅️ Volver al [[00 - Hidrostática (Índice)]]

## 🧃 La idea, explicada fácil

Cuando una fuerza se transmite a través de un **sólido** (como una soga), el valor de la fuerza **no cambia**. Si yo tiro de una soga con 50 N, del otro lado la soga tira con 50 N. Punto.

Pero cuando la fuerza se transmite a través de un **fluido**, la cosa cambia: el valor de la fuerza **puede modificarse mucho**. Pensá en dos jeringas conectadas por un tubo, una con un pistón fino y otra con un pistón grueso. Si empujás la fina con poca fuerza, en la gruesa aparece *otra* fuerza, distinta, para mantener el equilibrio.

> [!tip] La pregunta clave
> Si la fuerza "cambia" al pasar por el fluido, ¿hay algo que **no cambie**? Sí: la **presión**. Por eso en fluidos hablamos de presión y no de fuerza — es la magnitud que realmente se "conserva" al transmitirse.

## 📐 Fórmula de presión

$$p = \frac{F}{A}$$

La presión es la fuerza **perpendicular** a una superficie, repartida por unidad de área.

> [!info] La presión es un escalar
> La fuerza es un vector (tiene dirección). La presión, en cambio, es un **escalar**: no tiene dirección asociada. Por eso cuando te sumergís en el agua, sentís la misma presión sin importar si tenés la cabeza derecha o de costado.

## 🔑 Por qué la fuerza en un fluido siempre es perpendicular

En un fluido en equilibrio, la fuerza que se aplica sobre él (o que él aplica) **siempre es perpendicular a la superficie**. Si hubiera una componente paralela (tangencial), el fluido se pondría en movimiento — o sea, **fluiría**, y deja de estar en equilibrio.

## 🖼️ Ejemplos para visualizar

- **La chinchincheta:** la fuerza que el dedo hace sobre la cabeza chata (F₁) es igual a la que la punta hace sobre la pared (F₂). Pero como el área de la punta es muchísimo menor, la **presión en la punta es mucho mayor** — por eso entra en la pared.
- **Las dos jeringas:** la fuerza en el pistón grande (F₁) puede ser mayor que en el chico (F₂), pero en equilibrio las **presiones son iguales**: $\dfrac{F_1}{A_1} = \dfrac{F_2}{A_2}$.

## 🧮 Caso típico: presión de un cuerpo apoyado

Un bloque apoyado sobre una superficie también genera presión: es el cociente entre el peso del bloque y el área de apoyo.

$$p = \frac{P}{A}$$

Esto explica por ejemplo por qué un **taco aguja** genera muchísima más presión que un zapato común con la misma persona arriba (el peso es el mismo, pero el área de apoyo es muchísimo menor) — y por qué los **cimientos de un edificio** son mucho más anchos que las columnas: para repartir el peso en un área mayor y que el suelo lo aguante.

## 🧮 Ejercicios para practicar este tema

### Ejercicio 1
> Las suelas de los zapatos de una persona de 70 kg tienen un área de 100 cm² cada una. ¿Qué presión ejerce la persona sobre el suelo cuando está de pie?

**Cómo pensarlo:** de pie, el peso se reparte entre **las dos suelas** (área total = 200 cm² = 0,02 m²).

$$p = \frac{P}{A} = \frac{m \cdot g}{A} = \frac{70 \, kg \cdot 10 \, m/s^2}{0,02 \, m^2} = 35.000 \, Pa$$

> [!check] Respuesta
> $p = 35.000 \, Pa$

### Ejercicio 2
> A 150 m de profundidad en el fondo del mar hay una baldosa cuadrada de 20 cm de lado. Calcular la presión y la fuerza que ejerce el agua de mar sobre la baldosa.

**Cómo pensarlo:** primero hay que calcular la presión a esa profundidad usando el [[05 - Principio Fundamental de la Hidrostática (PFH)|PFH]] ($p = \delta \cdot g \cdot h$), y después usar $F = p \cdot A$ con el área de la baldosa ($A = 0,20 \, m \times 0,20 \, m = 0,04 \, m^2$).

> [!check] Respuesta de la guía
> $p = 1{,}538 \times 10^6 \, N/m^2$ ; $F = 61.500 \, N$

### Ejercicio 5
> Si la parte superior de tu cabeza tiene un área de 100 cm², ¿cuál es el peso del aire sobre vos? ¿Por qué no nos aplasta?

**Cómo pensarlo:** usá $p_{atm} \approx 101.300 \, Pa$ y despejá el peso: $P = p_{atm} \cdot A$. La razón por la que no nos aplasta es que **el aire también ejerce presión desde adentro de nuestro cuerpo** (en los pulmones, en los fluidos corporales), entonces las presiones se equilibran y no sentimos una fuerza neta.

> [!check] Respuesta
> $P = 1013 \, N$ (aprox.)

## ➡️ Seguís con

[[03 - Principio de Pascal]]
