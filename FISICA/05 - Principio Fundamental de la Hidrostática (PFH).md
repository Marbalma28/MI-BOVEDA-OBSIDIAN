---
tags: [fisica, cbc, hidrostatica]
---

# 05 - Principio Fundamental de la Hidrostática (PFH)

⬅️ Volver al [[00 - Hidrostática (Índice)]]

## 🧃 La idea, explicada fácil

Cuando te zambullís en una pileta, sentís que **la presión en los oídos aumenta cuanto más profundo vas**. Eso no es casualidad: en un líquido, **la presión crece con la profundidad**, porque cada capa de líquido tiene que "soportar" el peso de todo el líquido que tiene encima.

Este es probablemente **el concepto más importante de toda la unidad**, porque se usa en casi todos los ejercicios.

## 📐 La fórmula

$$p_2 - p_1 = \delta \cdot g \cdot (h_2 - h_1)$$

donde $h$ es la **profundidad** (¡no la altura! son conceptos opuestos: a mayor profundidad, mayor presión).

> [!quote] Enunciado formal
> "La diferencia de presiones entre dos puntos de un mismo líquido en equilibrio es igual al peso específico del líquido por la diferencia de profundidad."

### Forma simplificada (la que más vas a usar)

Si tomás como punto 1 la superficie libre del líquido (donde conocés la presión, por ejemplo la atmosférica) y el punto 2 a una profundidad $h$:

$$p = p_0 + \delta \cdot g \cdot h$$

donde $p_0$ es la presión en la superficie.

## 🧠 Por qué pasa esto (la intuición física)

Imaginate un cubito de líquido suspendido dentro del líquido, en equilibrio. Sobre ese cubito actúan:
1. Su **peso** (hacia abajo).
2. Las **fuerzas de presión** que el líquido de alrededor le hace en todas las caras.

Las fuerzas horizontales se cancelan entre sí (la presión empuja igual desde los costados opuestos). Pero en la dirección vertical, para que el cubito esté en equilibrio (no se hunda ni suba), la fuerza que empuja **desde abajo** tiene que ser mayor que la que empuja **desde arriba** — justamente para compensar el peso. Por eso: **más presión abajo que arriba**.

## 🔑 Ideas clave que se desprenden del PFH

- **La presión a una misma profundidad es siempre la misma**, sin importar la forma del recipiente. Si no fuera así, el líquido se movería de donde hay más presión a donde hay menos, hasta equilibrarse.
- Esto explica los **vasos comunicantes**: si tenés varios recipientes conectados, el líquido sube hasta la misma altura en todos, sin importar la forma de cada uno.
- Dos líquidos distintos a la misma altura generan presiones distintas en el fondo, proporcional a sus densidades. Por ejemplo, mercurio (13,6 veces más denso que el agua) genera 13,6 veces más presión que el agua a la misma altura.

## 🧮 Ejemplo resuelto (del material teórico)

> Un recipiente cerrado tiene una fase líquida y una gaseosa. La fase gaseosa está a presión constante de 2 atm. Si la presión a 75 cm de profundidad es 3 atm, ¿cuál es la presión a 1,5 m de profundidad?

**Manera intuitiva:** de la superficie a 75 cm, la presión aumentó 1 atm (de 2 a 3). Como la relación es lineal (proporcional a la profundidad), al bajar otros 75 cm (completando 1,5 m), aumenta **otro** 1 atm más → llega a 4 atm.

**Manera formal con el PFH:**

$$p_1 - p_0 = \delta \cdot g \cdot h_1 = 1 \, atm$$
$$p_2 - p_0 = \delta \cdot g \cdot (2h_1) = 2 \, atm$$
$$p_2 = p_0 + 2 \, atm = 4 \, atm$$

> [!tip] Esta "manera intuitiva" es oro
> Cuando la presión depende linealmente de la profundidad (mismo líquido, sin saltos), podés pensarlo como una regla de tres simple, sin necesidad de plantear ecuaciones. Es más rápido para el parcial.

## 🧮 Ejemplo resuelto 2: émbolos a distinta altura

> Un dispositivo con líquido de densidad 2,2 g/cm³ tiene un émbolo en un cilindro angosto (2 cm de diámetro) y otro lado abierto al aire (cilindro de 20 cm de diámetro). Hay un desnivel entre las superficies del líquido. ¿Qué fuerza hay que hacer en el émbolo chico para el equilibrio?

$$\Delta p = \delta \cdot g \cdot \Delta h = 2200 \, \frac{kg}{m^3} \cdot 9{,}8 \, \frac{m}{s^2} \cdot (1{,}3 - 0{,}5) \, m = 17.248 \, Pa$$

$$A = \pi r^2 = \pi (0,01 \, m)^2 = 0,000314 \, m^2$$

$$F = A \cdot \Delta p = 0,000314 \cdot 17.248 = 5,4 \, N \approx 553 \, gf$$

## 🧮 Ejercicios para practicar este tema

### Ejercicio 3
> La altura del agua en una bañera es 25 cm, y el tapón tiene radio 2 cm. Calcular:
> a) La superficie del tapón.
> b) La presión que soporta el tapón.
> c) La fuerza mínima para quitarlo.

**Cómo pensarlo:** a) $A = \pi r^2$. b) Presión a esa profundidad con el PFH (acá $p_0$ no hace falta sumarlo si piden la presión manométrica del agua, no la absoluta). c) $F = p \cdot A$.

> [!check] Respuesta
> a) $S = 0,00125 \, m^2$ ; b) $p = 2500 \, N/m^2$ ; c) $F = 3,14 \, N$

### Ejercicio 6
> Dos vasos A y B con agua en equilibrio. A: base 2 cm², altura de agua 10 cm. B: base 4 cm², altura de agua 5 cm. ¿Cuál es la presión a 4 cm de profundidad en cada uno? ¿Cuál es la presión en el fondo de cada uno? ¿Son las presiones totales?

**Cómo pensarlo:** la presión a una profundidad dada **no depende del área de la base**, solo de la profundidad y la densidad del líquido. Por eso a 4 cm de profundidad, la presión es la **misma** en ambos vasos (aunque tengan distinta base). En el fondo de cada vaso, la profundidad es distinta (10 cm en A, 5 cm en B), así que ahí sí difieren. Y no, no son las presiones totales (absolutas) porque falta sumar la presión atmosférica que actúa sobre la superficie libre — son presiones **manométricas**.

> [!check] Respuesta
> a) $p(4cm) = 400 \, Pa$ en ambos vasos
> b) $p_A(10cm) = 1000 \, Pa$ ; $p_B(5cm) = 500 \, Pa$
> c) No, son presiones manométricas.

### Ejercicio 8 — Tubo en U con dos líquidos
> En el tubo en U abierto hay dos líquidos inmiscibles de densidad $\rho_1$ y $\rho_2$. Si $h_1 = 2$ cm y $h_2 = 3$ cm, y el líquido de la rama izquierda es agua, ¿cuánto vale $\rho_2$?

**Cómo pensarlo (la técnica clásica de los tubos en U):** elegís un punto de referencia común a las dos ramas — normalmente la interfase entre los dos líquidos o el fondo del tubo — y planteás que la presión ahí es **la misma viniendo por cualquiera de las dos ramas**, porque están conectadas por el mismo líquido en equilibrio.

> [!check] Respuesta
> $\rho_2 = 666 \, kg/m^3$

### Ejercicio 9 — Tubo en U con tres líquidos
> El tubo en U tiene tres líquidos inmiscibles A, B y C. $\delta_A = 500 \, kg/m^3$, $\delta_C = 300 \, kg/m^3$. Datos: $\Delta h_1 = 15 \, cm$, $\Delta h_2 = 9 \, cm$, $d = 1 \, cm$. Calcular $\delta_B$.

**Cómo pensarlo:** mismo método: igualás presiones en un punto común (generalmente en el fondo del tubo, en el líquido B) calculando el aporte de presión de cada columna desde la superficie de cada rama hasta ese punto.

> [!check] Respuesta
> $\delta_B = 960 \, kg/m^3$

### Ejercicio 10 — Tres líquidos en un recipiente abierto
> Recipiente abierto de 1 m de altura con 3 líquidos inmiscibles: densidades 1 g/cm³, 0,8 g/cm³ y 13,6 g/cm³; con $x_1 = 20\,cm$, $x_2 = 70\,cm$, $x_3 = 1\,m$. Determinar la presión manométrica en el fondo. Opciones: a) 148,7 kPa, b) 47,4 kPa, c) 34,6 kPa, d) 3,46 kPa, e) 72,6 kPa, f) 46,8 kPa.

**Cómo pensarlo:** sumás el aporte de presión de **cada capa de líquido por separado**, usando el espesor de cada capa (no la profundidad total) y la densidad correspondiente a cada una:

$$p_{fondo} = \delta_1 \cdot g \cdot x_1 + \delta_2 \cdot g \cdot (x_2 - x_1) + \delta_3 \cdot g \cdot (x_3 - x_2)$$

> [!check] Respuesta
> Opción **b) 47,4 kPa**

### Ejercicio 11 — Mercurio y vapor de agua en un balón
> El sistema contiene mercurio hasta una altura $d = 20\,cm$. Calcular la presión que ejerce el vapor de agua en el balón.

**Cómo pensarlo:** el vapor de agua empuja hacia abajo sobre el mercurio. Hay que igualar la presión que ejerce el gas a través de la columna de mercurio con la presión atmosférica del otro lado, usando el PFH para relacionar ambos puntos a través de la diferencia de altura del mercurio.

> [!check] Respuesta
> $p = 74.100 \, Pa$

### Ejercicio 12 — Tubo cerrado con ampollas y mercurio
> Tubo cerrado en un extremo (ampolla) y abierto en el otro, con mercurio en las asas inferiores. Alturas dadas en mm. Presión atmosférica 760 mmHg. Se desprecian diferencias de presión con la altura en los gases. ¿Cuánto vale la presión en el interior de la ampolla cerrada?

**Cómo pensarlo:** como en los gases no hay diferencia de presión apreciable con la altura (son mucho menos densos que el mercurio), todo el "trabajo" de equilibrar presiones lo hace la columna de mercurio entre las dos ramas líquidas.

> [!check] Respuesta
> $p = 560 \, mmHg$

### Ejercicio 13 — Ampolla con gas y tubo en U con agua
> Una ampolla tiene gas a 98 kPa, unida a un tubo en U con agua, abierto del otro lado a la atmósfera (presión normal). ¿Cuál es la única opción correcta sobre la altura del agua en las ramas?

**Cómo pensarlo:** comparás la presión del gas (98 kPa) con la atmosférica (101,3 kPa). Como el gas tiene **menor** presión que la atmósfera, el aire "empuja más" desde el lado abierto, entonces el agua sube más del lado de la ampolla (el gas no puede "sostener" tanta agua). Calculás la diferencia de presión y la convertís en una altura de columna de agua con el PFH.

> [!check] Respuesta
> Opción **b)**: la diferencia de altura entre ramas es 33 cm, y la rama en contacto con la atmósfera tiene mayor altura.

## ➡️ Seguís con

[[06 - Presión Atmosférica - Presión Absoluta y Manométrica]]
