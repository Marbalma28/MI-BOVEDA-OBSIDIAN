---
tags: [fisica, cbc, hidrostatica]
---

# 06 - Presión Atmosférica - Presión Absoluta y Manométrica

⬅️ Volver al [[00 - Hidrostática (Índice)]]

## 🧃 La idea, explicada fácil

Vivimos en el fondo de un "océano de aire" de casi 100 km de altura. Todo ese aire pesa, y ese peso genera una presión sobre nosotros: la **presión atmosférica**. No la sentimos porque nuestro cuerpo también está "presurizado" por dentro, así que se compensa.

## 🔬 Cómo se mide: el experimento de Torricelli

Evangelista Torricelli (1608-1647) inventó el **barómetro de mercurio**: un tubo de vidrio largo, cerrado en un extremo, lleno de mercurio, que se invierte sobre un recipiente con mercurio. El mercurio baja dentro del tubo hasta estabilizarse a una altura de **76 cm**.

> [!info] ¿Por qué se estabiliza justo ahí?
> Porque la presión en la base de esa columna de 76 cm de mercurio **es igual** a la presión que ejerce toda la atmósfera (los ~100 km de aire) en la base. Es una forma ingeniosa de "medir" algo gigante (la atmósfera) con algo chiquito (76 cm de mercurio).

$$p_{atm} = \delta_{Hg} \cdot g \cdot h = 13.595,1 \, \frac{kg}{m^3} \cdot 9,80665 \, \frac{m}{s^2} \cdot 0,76 \, m \approx 101.325 \, Pa$$

Por eso el **mmHg** (también llamado **torr**, en honor a Torricelli) es una unidad de presión tan usada, sobre todo en medicina.

## ⚖️ Presión absoluta vs. presión manométrica

Esta es **la distinción más importante** de toda esta nota, y la que más confunde al principio.

> [!quote] Definiciones
> - **Presión absoluta**: es la presión "total", real, que hay en un punto.
> - **Presión manométrica**: es la diferencia entre la presión absoluta y la presión atmosférica. Es lo que mide un **manómetro** (instrumento que casi siempre mide presión *relativa* a la atmósfera, no la presión total).

$$p_{manométrica} = p_{absoluta} - p_{atm}$$

> [!tip] Ejemplo de la vida real: el neumático
> Cuando inflás un auto a "32 psi", ese valor que lee el manómetro de la estación de servicio es la presión **manométrica** (el "extra" sobre la atmósfera). La presión **absoluta** real dentro del neumático es $32 \, psi + 14,7 \, psi (1 \, atm) \approx 46 \, psi$. El neumático "desinflado" en realidad ya tiene 1 atm adentro (la atmosférica), por eso no está realmente vacío.

## 🧮 Ejemplo resuelto (del material teórico)

> Se conoce la presión absoluta en tres puntos de una cañería: 110 cmHg, 90 cmHg y 70 cmHg. ¿Cuáles son las presiones manométricas correspondientes?

Restás la presión atmosférica (76 cmHg) a cada una:

$$110 - 76 = 34 \, cmHg \qquad 90 - 76 = 14 \, cmHg \qquad 70 - 76 = -6 \, cmHg$$

> [!info] ¿Una presión manométrica negativa? ¡Sí, existe!
> Significa que la presión absoluta en ese punto es **menor** que la atmosférica (hay una especie de "vacío parcial" relativo). Es perfectamente normal y aparece, por ejemplo, en sistemas de aspiración. *(La presión absoluta, en cambio, no puede ser negativa en un fluido en reposo normal — no tiene sentido físico una presión "menos que nada".)*

## 📉 La presión atmosférica cambia con la altura (y no es lineal)

A diferencia de un líquido (donde la presión sube linealmente con la profundidad porque la densidad es constante), en la atmósfera la **densidad del aire también disminuye con la altura**. Por eso la curva de presión vs. altura **no es una recta**, sino una curva que decae cada vez más lento.

| Altura (m) | Presión (hPa) | Densidad (kg/m³) |
|---|---|---|
| 0 | 1013 | 1,226 |
| 1000 | 898,6 | 1,112 |
| 2000 | 794,8 | 1,007 |
| 5000 | 540 | 0,736 |
| 10000 | 264,1 | 0,413 |
| 15000 | 120,3 | 0,194 |

> [!question] Pregunta para pensar (aparece en la guía teórica)
> Si a 10 km de altura la presión es solo el 20% de la presión a nivel del mar, y el PFH dice que la diferencia de presión es proporcional a la diferencia de altura... ¿por qué el gráfico no es una recta?
>
> **Respuesta:** porque en el PFH, $\delta$ (la densidad) se asume **constante** — eso es válido para líquidos, que son casi incompresibles. Pero el aire es un gas: **se comprime**, así que su densidad **no es constante**, va disminuyendo a medida que subís (hay menos aire "encima" empujando hacia abajo). Como $\delta$ va cambiando, la relación entre presión y altura deja de ser lineal.

## 🧮 Ejercicios para practicar este tema

Los ejercicios de presión absoluta/manométrica suelen combinarse con el PFH — ver también [[05 - Principio Fundamental de la Hidrostática (PFH)]]. El ejercicio 6 (apartado c) de esa nota es un buen ejemplo: ahí se pregunta explícitamente si las presiones calculadas son "totales" (absolutas) o no.

### Pregunta conceptual (de la guía)
> Si la presión sanguínea de una persona oscila entre 12 y 8 cmHg, y la presión del aire exterior es 76 cmHg, en una herida debería entrar aire en vez de salir sangre. ¿Qué está mal en ese argumento?

**Pista para resolverla:** los 12 y 8 cmHg que mide el tensiómetro son valores **manométricos** (relativos a la atmósfera), no absolutos. La presión sanguínea **absoluta** real es mucho mayor: $76 + 12 = 88 \, cmHg$ y $76 + 8 = 84 \, cmHg$. Por lo tanto, la sangre sí tiene más presión absoluta que el aire exterior, y por eso sale sangre (y no entra aire) en una herida.

## ➡️ Seguís con

[[07 - Principio de Arquímedes y Flotación]]
