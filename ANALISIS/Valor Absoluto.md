---
tags: [practica1, valor-absoluto, modulo, parcial]
estado: completo
tema: Números Reales
catedra: Cabana – Análisis Matemático A (066) – UBA XXI
---

# Valor Absoluto

## Definición

$$|a| = \begin{cases} a & \text{si } a \geq 0 \\ -a & \text{si } a < 0 \end{cases}$$

> **Interpretación geométrica:** $|a|$ es la **distancia** de $a$ al cero en la recta real.
> $|a - b|$ es la **distancia** entre $a$ y $b$.

---

## Propiedades

| Propiedad | Fórmula |
|-----------|---------|
| Simetría | $|a| = |-a|$ |
| Cero | $|a| = 0 \iff a = 0$ |
| Producto | $|a \cdot b| = |a| \cdot |b|$ |
| No negatividad | $|a| \geq 0$ siempre |

---

## Reglas para resolver con módulo

Si $b > 0$:

### Con $\leq$ (adentro del intervalo)

$$|x| \leq b \iff -b \leq x \leq b$$

$$|x - a| \leq b \iff -b + a \leq x \leq b + a$$

### Con $\geq$ (afuera del intervalo)

$$|x| \geq b \iff x \leq -b \quad \text{ó} \quad x \geq b$$

$$|x - a| \geq b \iff x \leq -b + a \quad \text{ó} \quad x \geq b + a$$

---

## Paso a paso: resolver $|x - 2| = 3$

**Método analítico:**

Caso 1: $x \geq 2$ → $|x-2| = x-2$

$$x - 2 = 3 \Rightarrow x = 5 \checkmark$$

Caso 2: $x < 2$ → $|x-2| = -(x-2) = -x+2$

$$-x + 2 = 3 \Rightarrow x = -1 \checkmark$$

$$S = \{-1,\ 5\}$$

**Interpretación geométrica:** los números a distancia 3 del punto 2 en la recta.

---

## Ejercicios clave — Ej. 1.3 con módulo

| Conjunto | Resolución | Intervalo |
|---------|-----------|-----------|
| $\|x\| < 2$ | $-2 < x < 2$ | $(-2, 2)$ |
| $\|x - 3\| < 2$ | $1 < x < 5$ | $(1, 5)$ |
| $\|x\| > 5$ | $x < -5$ ó $x > 5$ | $(-\infty,-5) \cup (5,+\infty)$ |
| $\|x - 3\| \geq 2$ | $x \leq 1$ ó $x \geq 5$ | $(-\infty,1] \cup [5,+\infty)$ |

---

## Ejercicio clave — Ej. 1.10

**a.** $|x| \leq 3$ y $x > -\dfrac{1}{2}$

- $|x| \leq 3 \Rightarrow -3 \leq x \leq 3$
- Intersección con $x > -\dfrac{1}{2}$:

$$S = \left(-\frac{1}{2},\ 3\right]$$

**b.** $|x - 1| = 1 - x$

El módulo siempre es $\geq 0$, entonces $1 - x \geq 0 \Rightarrow x \leq 1$.

Para $x \leq 1$: $|x-1| = -(x-1) = -x+1$

$$-x + 1 = 1 - x \Rightarrow 0 = 0 \quad \text{(siempre verdadero)}$$

$$S = (-\infty, 1]$$

---

## Ejercicio clave — Ej. 1.12 (viaje con módulo)

Una persona hace paradas cuando:

- $|x - 25| \leq 25 \Rightarrow 0 \leq x \leq 50$ → parada 1 en $x = 50$ km
- $|x - 85| \leq 35 \Rightarrow 50 \leq x \leq 120$ → parada 2 en $x = 120$ km
- $|x - 140| \leq 20 \Rightarrow 120 \leq x \leq 160$ → parada 3 en $x = 160$ km

**Respuestas:**
- Total recorrido: **160 km**
- Distancias desde el origen: 50 km, 120 km, 160 km
- Entre pueblos: 70 km (del 1° al 2°) y 40 km (del 2° al 3°)

---

## Errores frecuentes

> [!warning] $|x - a| = b$ tiene DOS soluciones
> Siempre planteá los dos casos. No cancelar el módulo sin analizar.

> [!warning] $|x| \geq b$ da dos ramas separadas
> No es un intervalo único sino la **unión** de dos intervalos.

> [!warning] Resultado negativo en el módulo
> Si llegás a $|x - a| = -3$, no tiene solución (el módulo nunca es negativo).

---

## Links relacionados

- [[Intervalos]]
- [[Inecuaciones]]
- [[Conjuntos Numericos]]
